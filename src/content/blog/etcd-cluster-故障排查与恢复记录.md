---
title: "etcd 集群故障排查与恢复记录"
description: "一次 Kubernetes 环境中 etcd 集群失去 quorum、成员数据损坏后的排查与恢复记录。"
date: "2026-07-28T06:33:00.981Z"
draft: false
sticky: false
heroImage: ''
showHeroImage: false
tags:
  - etcd
  - Kubernetes
  - Raft
categories:
  - 故障排查
series: []
comments: true
sidebar:
  enable: true
  toc: true
  relatedPosts: true
---

# etcd-cluster-故障排查与恢复记录

> 文档类型：生产故障排查与恢复记录 / 可复用 Runbook
> 环境：Kubernetes `<namespace>` 命名空间
> 组件：`etcd-cluster` StatefulSet
> 故障处理日期：2026-07-28（Asia/Shanghai）
> etcd 版本：`3.3.0+git`（内部构建，Git SHA `<internal-git-sha>`）
> 容器镜像：`registry.internal.example:5000/<project>/etcd:1.1.21.6`
> 文档状态：恢复完成，三成员健康

---

## 1. 摘要

本次故障发生在 etcd 灾难恢复后的成员扩容阶段。

恢复初始状态只有 `etcd-cluster-2` 一个有效成员。执行 `member add etcd-cluster-0` 后，集群成员数从 1 变成 2，法定票数（quorum）立即从 1 变成 2；但 `member-0` 尚未真正启动并加入 Raft，因此集群随即失去 quorum。后续的 `member add member-1`、`member list` 等需要共识的请求均表现为 `context deadline exceeded`。

在继续恢复过程中，还暴露出 Bitnami 启动脚本、成员身份文件和不完整 Raft WAL 之间的连锁问题：

1. Bitnami 启动脚本等待“集群健康”后才自动添加自身，但集群又必须等待新成员启动才能恢复健康，形成循环等待。
2. 临时启动新成员虽然恢复了 quorum，但未及时持久化 Bitnami 使用的 `member_id` 文件；后续启动脚本将本地数据识别为无效成员数据。
3. 一次不完整的成员数据目录包含了初始化状态，但 Raft WAL 的 `lastIndex` 仍为 0。成员收到 leader 的高位 commit index 后发生 panic：

   ```text
   tocommit(3171001) is out of range [lastIndex(0)]
   Was the raft log corrupted, truncated, or lost?
   ```

最终采用的恢复方式是：

- 从健康 leader 制作并校验快照；
- 从 membership 中移除损坏的旧 `member-0`；
- 保留损坏数据现场，创建空数据目录；
- 让集群登记新的 `member-0` member；
- 临时直接启动新 member，等待 799 MB 数据和 Raft index 完整同步；
- 在进程仍运行时持久化新的 member ID；
- 重建正式 Pod，并验证三成员状态、DB 大小、Raft term/index 和 Pod Ready 状态。

最终结果：

| 成员 | Member ID | 状态 | DB 大小 | 角色 |
|---|---|---:|---:|---|
| `etcd-cluster-0` | `<member-id-0>` | started / Ready | 799 MB | follower |
| `etcd-cluster-1` | `<member-id-1>` | started / Ready | 799 MB | follower |
| `etcd-cluster-2` | `<member-id-2>` | started / Ready | 799 MB | leader |

三节点 Raft term 均为 `5976`，Raft index 只相差 1～2，无 endpoint error。

---

## 2. 影响范围

### 2.1 直接影响

- 单成员恢复后添加第二成员期间，etcd 失去 quorum。
- 需要共识的 etcd 请求超时，包括 membership 变更和线性一致性请求。
- `member-0` 一度进入 `CrashLoopBackOff`。
- `member-0` 的 endpoint 一度不可达，但 `member-1 + member-2` 恢复后可维持 2/3 quorum。

### 2.2 未发现的数据损失

- 恢复前从 leader 生成的 snapshot 状态：

  | HASH | REVISION | TOTAL KEYS | TOTAL SIZE |
  |---|---:|---:|---:|
  | `c9e81996` | `318535` | `63925` | `799 MB` |

- 快照已复制到控制节点：

  ```text
  /backup/etcd-before-replace-member.db
  ```

- 最终三个 endpoint 的 DB 大小均为 799 MB，Raft applied index 对齐。

---

## 3. 环境与关键配置

### 3.1 Kubernetes 对象

```text
Namespace:        <namespace>
StatefulSet:      etcd-cluster
Replicas:         3
UpdateStrategy:   RollingUpdate
Headless Service: etcd-cluster-headless
Client Port:      2389
Peer Port:        2380
```

### 3.2 数据卷

| Pod | PVC | 说明 |
|---|---|---|
| `member-0` | `data-etcd-cluster-0` | 本次新建，100 GiB |
| `member-1` | `data-etcd-cluster-1` | 本次新建，100 GiB |
| `member-2` | `data-etcd-cluster-2` | 原有恢复数据，100 GiB |

etcd 数据目录：

```text
/bitnami/etcd/data
```

Bitnami 成员身份文件：

```text
/bitnami/etcd/data/member_id
```

### 3.3 与故障相关的配置

```text
ETCD_STRICT_RECONFIG_CHECK=false
ETCD_DISASTER_RECOVERY=no
ETCD_ON_K8S=yes
ETCD_INITIAL_CLUSTER_TOKEN=<cluster-token>
```

`ETCD_STRICT_RECONFIG_CHECK=false` 是故障发生前已有的配置，并非本次恢复过程中修改。

---

## 4. etcd 技术背景

### 4.1 Quorum 如何计算

etcd 使用 Raft 共识算法，成员数为 `N` 时：

```text
quorum = floor(N / 2) + 1
```

| 成员数 | Quorum | 可容忍故障数 |
|---:|---:|---:|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

两成员集群并不比单成员更可靠：任意一个成员不可用都会失去 quorum。

### 4.2 添加成员是两阶段操作

etcd 添加成员不是“启动 Pod 即加入”，而是两个独立阶段：

1. 向现有集群提交 `member add`，更新 Raft membership；
2. 使用命令返回的 `ETCD_INITIAL_CLUSTER`、peer URL 和 `existing` 状态启动新成员。

一旦第一阶段提交成功，新成员即计入 quorum，即使其进程尚未启动。

本次第一次 `member add member-0` 后：

```text
membership:  member-2 + member-0
quorum:      2
started:     1
```

因此集群无法继续提交任何共识请求，直到 `member-0` 真正启动。

### 4.3 `strict-reconfig-check`

当 `ETCD_STRICT_RECONFIG_CHECK=true` 时，etcd 会拒绝那些在变更后无法保持 quorum 的 membership 操作。

当其为 `false` 时，管理员可以提交危险的成员变更。本次从单成员增加到双成员的操作正是因此得以提交。

该配置不影响正常读写性能，只影响 `member add/remove/update` 等重配置请求。

### 4.4 Bitnami 的 `member_id` 机制

此镜像额外使用：

```text
/bitnami/etcd/data/member_id
```

记录本地 Pod 对应的 etcd member ID。

相关脚本逻辑：

```bash
if [[ ! -d "${ETCD_DATA_DIR}/member/snap" ]] &&
   is_empty_value "$(get_member_id)"; then
    rm -rf "${ETCD_DATA_DIR:?}/"*
fi
```

这意味着：

- 只恢复 `member` 数据但未正确保存 `member_id`，会进入异常判断；
- 只写 `member_id` 而没有完整 WAL/snapshot，也可能让脚本将目录当作“已有部署”，但 etcd 本身无法安全重启；
- 必须同时保证 member ID 正确、WAL 完整、snapshot/backend 已同步。

### 4.5 Snapshot、backend DB 与 WAL 的区别

etcd 数据目录至少包含：

```text
member/snap/db   # MVCC backend 数据库
member/snap/     # Raft snapshot
member/wal/      # Raft Write-Ahead Log
```

DB 大小达到 799 MB 不等于 WAL 一定完整。成员重启时，Raft 需要根据 snapshot 和 WAL 恢复 `lastIndex`、commit index、term 等状态。

本次 panic 的本质是：

```text
leader commit index ≈ 3,171,001
local lastIndex      = 0
```

本地成员以“已初始化成员”模式重启，却没有足够的 WAL/snapshot 来承接 leader 的 commit index。

---

## 5. 排查思路图

```mermaid
flowchart TD
    A["发现 member add / member list 超时"] --> B["确认当前 membership 与 started 成员数"]
    B --> C{"是否满足 quorum？"}
    C -- "否" --> D["停止继续 add/remove；保护唯一有效数据成员"]
    D --> E["检查新成员 DNS、Peer 2380、PVC、启动日志"]
    E --> F{"新成员是否已登记？"}
    F -- "否" --> G["仅在健康集群上执行一次 member add"]
    F -- "是" --> H["不得重复 member add"]
    G --> H
    H --> I["使用 existing 配置临时启动已登记成员"]
    I --> J["核对 member ID、DB size、Raft term/index"]
    J --> K{"是否完整同步且无 Raft panic？"}
    K -- "否" --> L["快照保护现有健康数据"]
    L --> M["移除损坏 member；保留损坏目录"]
    M --> N["创建空数据目录并登记新 member"]
    N --> I
    K -- "是" --> O["持久化 Bitnami member_id"]
    O --> P["停止临时进程并修正目录属主"]
    P --> Q["重建正式 Pod"]
    Q --> R{"3 Pods Ready 且 3 members started？"}
    R -- "否" --> S["检查 etcd.log、WAL、身份文件与认证告警"]
    S --> J
    R -- "是" --> T["制作最终快照、清理辅助资源、业务验证"]
```

---

## 6. 详细排查与恢复过程

### 6.1 初始状态：只有 member-2 是有效成员

执行：

```bash
kubectl exec -n <namespace> etcd-cluster-2 -- sh -c '
etcdctl --endpoints=127.0.0.1:2389 \
  --user=<admin-user>:<password-variable> \
  member list -w table
'
```

初始 membership：

```text
<member-id-2>  started  etcd-cluster-2
```

Pod 状态：

```text
member-0   0/1 Running
member-1   0/1 Running
member-2   1/1 Running
```

结论：`member-2` 是唯一有效、唯一持有恢复数据的成员，必须优先保护，不能随意重启或删除其 PVC。

### 6.2 第一次添加 member-0 后失去 quorum

执行：

```bash
etcdctl member add etcd-cluster-0 \
  --peer-urls=http://etcd-cluster-0.etcd-cluster-headless.<namespace>.svc.cluster.local:2380
```

成功登记：

```text
Member <old-member-id-0> added
```

随后添加 `member-1` 和查询 member list 均失败：

```text
rpc error: code = DeadlineExceeded
Error: context deadline exceeded
```

结论：第一次 `member add` 已经改变 quorum。此时不应继续添加第三成员，必须先让 `member-0` 启动。

### 6.3 排除 DNS、Service 和 PVC 问题

DNS：

```text
etcd-cluster-0... -> 100.99.x.x
```

EndpointSlice 同时包含三个 Pod IP，peer/client 端口为 2380/2389。

PVC 状态均为 Bound，`member-0/1` 是新 PVC，`member-2` 是原有 PVC。

结论：问题不在 Kubernetes DNS、EndpointSlice 或 PVC 绑定，而在 etcd membership 与启动逻辑。

### 6.4 识别 Bitnami 循环等待

`member-0` 日志：

```text
There is no data from previous deployments
Adding new member to existing cluster
Cluster not healthy, not adding self to cluster for now, keeping trying...
```

形成的循环：

```text
Bitnami 等待集群健康后自动 add/self
          ↑                     ↓
集群等待 member-0 启动后恢复 quorum
```

### 6.5 临时启动 member-0，恢复两成员 quorum

读取 `new_member_envs` 后发现其内容与第一次成功 `member add` 的结果一致：

```text
ETCD_NAME=etcd-cluster-0
ETCD_INITIAL_CLUSTER=member-0,member-2
ETCD_INITIAL_CLUSTER_STATE=existing
```

通过直接执行 etcd，绕开 Bitnami 的健康检查循环，使 `member-0` 以已登记成员身份启动。

验证结果：

```text
member-2  799 MB  leader
member-0  799 MB  follower
Raft term  5929
```

两成员 membership 均为 `started`，quorum 恢复。

### 6.6 member-1 自动加入

集群恢复健康后，等待中的 `member-1` Bitnami 脚本自动完成 member add 和启动。

新 member：

```text
<member-id-1>  etcd-cluster-1
```

此时 membership 达到三成员。

### 6.7 member-0 重启后数据被识别异常

首次临时恢复时没有同步保存 Bitnami 的 `member_id`。重建后，启动脚本再次尝试 add self，返回：

```text
Peer URLs already exists
```

通过脚本源码确认：

```bash
etcd_store_member_id() {
    echo "$member_id" > "${ETCD_DATA_DIR}/member_id"
}
```

并发现当 `member/snap` 和 `member_id` 不符合预期时，脚本可能清理数据目录。

### 6.8 使用辅助 Pod 稳定访问 PVC

由于 `member-0` 处于 CrashLoop，`kubectl exec` 可用窗口太短，创建临时 Pod：

```text
etcd-member0-pvc-helper
```

该 Pod：

- 调度到 `worker-node.internal.example`；
- 只挂载 `data-etcd-cluster-0`；
- 用于检查、备份和原子写入 member ID；
- 不运行 etcd，不参与 Service。

### 6.9 定位最终 Raft panic

服务端日志位于：

```text
/opt/bitnami/etcd/log/etcd.log
```

确认真正退出原因：

```text
restarting member <old-member-id-0> ... at commit index 0
newRaft ... commit: 0, applied: 0, lastindex: 0
tocommit(3171001) is out of range [lastIndex(0)]
```

结论：旧 `member-0` 本地 Raft 状态不完整，不能继续用 member ID `<old-member-id-0>` 启动。

### 6.10 在破坏性操作前制作快照

从 `member-2` leader 生成快照：

```bash
etcdctl --endpoints=127.0.0.1:2389 \
  --user=<admin-user>:<password-variable> \
  snapshot save /tmp/etcd-before-replace-member.db
```

校验：

```text
HASH        c9e81996
REVISION    318535
TOTAL KEYS  63925
TOTAL SIZE  799 MB
```

复制到控制节点：

```text
/backup/etcd-before-replace-member.db
```

### 6.11 移除损坏 member

先确认 `member-1/2` 都健康、Raft term/index 正常，再执行：

```bash
etcdctl member remove <old-member-id-0>
```

结果：

```text
Member <old-member-id-0> removed
```

此时健康 membership：

```text
member-1 + member-2
```

两成员均运行，因此仍满足 quorum=2。

### 6.12 保留损坏数据，创建空目录

损坏目录没有直接删除，而是移动为：

```text
/bitnami/etcd/data.corrupt-<old-member-id>-<date>
```

并创建新的空数据目录。

这样既避免旧 WAL 干扰，又保留现场用于后续分析。

### 6.13 自动 add 超时，但服务端实际已提交

`member-0` 自动 add 首次返回超时：

```text
context deadline exceeded
```

但随后查询 membership 发现服务端已经提交：

```text
<member-id-0>  unstarted
peer URL: http://etcd-cluster-0...:2380
```

后续重复 add 返回：

```text
Peer URLs already exists
```

这是重要判断点：客户端超时不代表服务端一定未提交。必须重新查询 membership，不能盲目重试。

### 6.14 临时启动新 member 并等待完整同步

以新的 member ID 所对应的三成员 `existing` 配置直接启动 `member-0`。

完整同步后：

| endpoint | member ID | DB size | term | index |
|---|---|---:|---:|---:|
| member-0 | `<member-id-0>` | 799 MB | 5976 | 3172006 |
| member-1 | `<member-id-1>` | 799 MB | 5976 | 3172008 |
| member-2 | `<member-id-2>` | 799 MB | 5976 | 3172010 |

确认完整同步后，在临时进程仍运行时写入：

```text
/bitnami/etcd/data/member_id = <member-id-0>
```

并修正数据目录 UID/GID 为 `1000:1000`。

### 6.15 正式 Pod 恢复

正式 Pod 重建后：

```text
member-0  1/1 Running  restart=0
member-1  1/1 Running
member-2  1/1 Running
```

最终 membership：

```text
<member-id-1>  started  member-1
<member-id-2>  started  member-2
<member-id-0>  started  member-0
```

最终 endpoint status：

```text
member-0  799 MB  follower  term 5976  index 3172738
member-1  799 MB  follower  term 5976  index 3172739
member-2  799 MB  leader    term 5976  index 3172740
```

### 6.16 临时资源清理

已删除：

```text
Pod/<namespace>/etcd-member0-pvc-helper
```

保留：

```text
/backup/etcd-before-replace-member.db
/bitnami/etcd/data.corrupt-<old-member-id>-<date>
```

损坏目录建议在业务稳定验证 24～72 小时后再清理。

---

## 7. 根因分析

### 7.1 直接根因

在单成员恢复状态下执行 `member add member-0`，将集群从 1 成员变更为 2 成员，但新成员未能立即启动。

因为：

```text
2-member quorum = 2
started members = 1
```

集群失去 quorum。

### 7.2 促成因素

1. **`ETCD_STRICT_RECONFIG_CHECK=false`**
   - 允许提交会立即导致 quorum 不足的 membership 变更。

2. **Bitnami 自动加入逻辑与手工 member add 冲突**
   - 手工已经登记 member；
   - Bitnami 脚本仍尝试 add self；
   - 重复请求得到 `Peer URLs already exists`。

3. **Bitnami 额外依赖 `member_id` 文件**
   - etcd 自身 membership 与容器脚本身份状态不一致。

4. **大数据量与短暂启动窗口**
   - DB 约 799 MB；
   - 新成员需要足够时间完成 snapshot/WAL 同步；
   - 仅启动几秒后停止可能留下不可重启的 Raft 状态。

5. **etcd 版本较旧**
   - 当前为 3.3.0 内部构建；
   - 没有较新版本 learner member 的安全扩容机制；
   - simple token 在多成员场景下出现大量 `invalid auth token` 告警。

### 7.3 根因链路

```text
单成员恢复
  → strict check 已关闭
  → 手工 add 第二成员成功提交
  → 第二成员未启动
  → 2-member 集群失去 quorum
  → Bitnami 等待健康、etcd 等待成员，形成循环
  → 临时启动后 member_id 未同步持久化
  → 本地 member/WAL 状态不完整
  → 重启收到高 commit index
  → lastIndex(0) panic
```

---

## 8. 排查中的关键判断原则

### 8.1 超时不等于请求未提交

本次新 member `<member-id-0>` 的第一次 add 返回了超时，但 membership 已经更新。

任何 membership 请求超时后，都必须先执行：

```bash
etcdctl member list -w table
```

确认服务端状态，不能直接重复 add。

### 8.2 `started` 不等于 Pod 一定 Ready

member list 中的 `started` 反映 etcd membership/client URL 状态；Kubernetes `Ready` 还受 readiness probe、认证、网络等影响。

必须同时检查：

```bash
kubectl get pod
etcdctl member list
etcdctl endpoint status
```

### 8.3 DB 大小一致不等于 WAL 一定安全

还必须核对：

- member ID；
- Raft term；
- Raft index；
- applied index；
- etcd.log 是否有 WAL、snapshot 或 commit panic；
- 重启后能否稳定恢复。

### 8.4 永远优先保护仍有 quorum 的健康成员

当 `member-1/2` 已恢复 2/3 quorum 后：

- 不同时重启它们；
- 不在没有快照时执行破坏性操作；
- 一次只处理一个损坏成员。

---

## 9. 建议的标准恢复 Runbook

### 9.1 恢复前

1. 明确 etcd 版本、镜像、端口、TLS/认证参数。
2. 记录所有 member ID、peer URL、client URL。
3. 对仍可工作的 leader 立即制作 snapshot。
4. 校验 snapshot hash、revision、keys、size，并复制到集群外。
5. 暂停业务侧高风险写入或进入维护窗口。

### 9.2 失去多数派时

1. 不继续执行 member add/remove。
2. 从有效 snapshot 恢复一个新的逻辑集群。
3. 恢复后的 membership 应在 restore 阶段一次性规划，而不是依赖错误的旧 membership。
4. Kubernetes 场景注意 revision 回退和 informer/watch 缓存问题；较新 etcd 应考虑 revision bump 和 mark-compacted。

### 9.3 替换单个损坏 member 时

1. 确认其余两个成员健康。
2. 制作快照。
3. `member remove <old-id>`。
4. 备份或移动旧数据目录。
5. 创建空数据目录。
6. 只执行一次 `member add`。
7. 如果命令超时，先查 member list。
8. 使用 add 返回的完整 existing 配置启动新成员。
9. 等待 DB、term、index 全部同步。
10. 持久化 Bitnami `member_id`。
11. 重启验证。

---

## 10. 对当前 etcd 集群的改进建议

### 10.1 高优先级

#### A. 建立自动、异地、可验证的快照

建议：

- 至少每日快照；
- 快照保存到集群外对象存储或备份系统；
- 自动执行 `snapshot status`；
- 定期做离线恢复演练；
- 设置保留周期和不可变备份策略。

只有“成功生成文件”不等于备份有效，必须验证可恢复性。

#### B. 轮换已暴露的 root 密码

本次排查中，健康检查命令将密码放在命令行参数：

```text
etcdctl --user <admin-user>:<password>
```

密码会出现在：

- `ps` 输出；
- 排障记录；
- 审计日志；
- 终端历史。

建议恢复后立即轮换，并评估通过文件、Secret 或更安全认证方式传递凭据。

#### C. 建立成员变更审批和检查清单

所有 `member add/remove/update` 前必须确认：

- 当前成员数；
- 当前 started 数；
- 变更后 quorum；
- 新 peer URL 可解析、可连接；
- 新数据目录为空；
- 启动参数已准备好；
- 快照已成功。

### 10.2 中优先级

#### D. 评估将 strict reconfiguration check 恢复为 true

当前 `false` 是原有配置，不属于本次回滚项，可以在维护窗口评估修改。

三成员稳定集群中建议使用：

```text
ETCD_STRICT_RECONFIG_CHECK=true
```

修改时应：

1. 将 StatefulSet 更新策略临时改为 `OnDelete`；
2. 修改模板；
3. 一次只重启一个 follower；
4. 每次验证恢复后再处理下一个；
5. leader 最后重启。

#### E. 升级 etcd

`3.3.0+git` 已非常老旧。建议评估升级到受支持的稳定版本。

升级收益包括：

- 更完善的 learner member 机制；
- 更好的恢复工具和文档；
- revision bump / mark-compacted 等能力；
- 安全和稳定性修复；
- 更好的 metrics、告警和运维体验。

升级必须按官方版本跨度逐级进行，不应跨多个大版本直接替换。

#### F. 修正 Bitnami 启动脚本与大数据 member 加入流程

当前脚本存在以下运维风险：

- 自动 add 与手工 add 容易冲突；
- `member_id` 是额外状态；
- 后台 etcd 启动时间固定，仅等待少量秒数；
- 799 MB 数据同步可能超过脚本假设；
- 客户端超时后会重复 add。

建议让初始化流程变为幂等：

1. 先按 peer URL 查询 member 是否已存在；
2. 已存在则复用 member ID，不重复 add；
3. 等待本地 endpoint status 的 DB/index 达标；
4. 再持久化 member ID；
5. 最后退出初始化阶段。

### 10.3 可观测性建议

建议告警：

- `etcd_server_has_leader == 0`
- leader changes 频率异常
- member 数量与 StatefulSet replicas 不一致
- endpoint health 失败
- DB quota / NOSPACE alarm
- proposal failed / pending proposals
- WAL fsync 和 backend commit 延迟
- Pod Ready 数少于 3
- Raft applied index 长时间偏离
- snapshot 任务失败或快照过期

---

## 11. 恢复后的验证清单

- [x] 三个 Pod 均为 `1/1 Running`
- [x] `member-0` restart count 为 0
- [x] 三个 member 均为 `started`
- [x] 三个 endpoint DB size 均为 799 MB
- [x] Raft term 一致
- [x] Raft index/applied index 接近
- [x] endpoint 无错误
- [x] 新 `member-0` member ID 已持久化
- [x] 恢复前快照已生成并复制到集群外
- [x] 临时 PVC helper Pod 已删除
- [x] 损坏数据目录已隔离保留
- [ ] 业务侧读写与关键功能回归验证
- [ ] root 密码轮换
- [ ] 24～72 小时后评估清理损坏目录
- [ ] 制定 etcd 升级计划
- [ ] 建立自动快照与恢复演练

---

## 12. 常用核验命令

### Pod 状态

```bash
kubectl get pod -n <namespace> | grep etcd-cluster
```

### Member list

```bash
kubectl exec -n <namespace> etcd-cluster-2 -- sh -c '
etcdctl --endpoints=127.0.0.1:2389 \
  --user=<admin-user>:<password-variable> \
  member list -w table
'
```

### 三 endpoint 状态

```bash
kubectl exec -n <namespace> etcd-cluster-2 -- sh -c '
etcdctl \
  --endpoints=http://etcd-cluster-0.etcd-cluster-headless.<namespace>.svc.cluster.local:2389,http://etcd-cluster-1.etcd-cluster-headless.<namespace>.svc.cluster.local:2389,http://etcd-cluster-2.etcd-cluster-headless.<namespace>.svc.cluster.local:2389 \
  --user=<admin-user>:<password-variable> \
  endpoint status -w table
'
```

### Alarm

```bash
kubectl exec -n <namespace> etcd-cluster-2 -- sh -c '
etcdctl --endpoints=127.0.0.1:2389 \
  --user=<admin-user>:<password-variable> \
  alarm list
'
```

### Snapshot

```bash
kubectl exec -n <namespace> etcd-cluster-2 -- sh -c '
etcdctl --endpoints=127.0.0.1:2389 \
  --user=<admin-user>:<password-variable> \
  snapshot save /tmp/etcd-snapshot.db
'

kubectl exec -n <namespace> etcd-cluster-2 -- \
  etcdctl snapshot status /tmp/etcd-snapshot.db -w table
```

---

## 13. 参考资料

- [etcd Runtime reconfiguration](https://etcd.io/docs/v3.5/op-guide/runtime-configuration/)
- [etcd Design of runtime reconfiguration](https://etcd.io/docs/v3.5/op-guide/runtime-reconf-design/)
- [etcd Disaster recovery](https://etcd.io/docs/v3.7/op-guide/recovery/)
- [etcd Clustering guide](https://etcd.io/docs/v3.5/op-guide/clustering/)

> 注意：当前运行的是内部构建的 etcd 3.3.0，参考较新文档时必须核对版本差异，特别是 learner、`etcdutl`、revision bump 和 snapshot restore 参数。

---

## 14. 最终结论

本次故障不是单一命令错误，而是以下因素叠加：

- 单成员恢复后的敏感扩容窗口；
- 关闭 strict reconfiguration check；
- 两成员 quorum 的天然风险；
- 手工 membership 与 Bitnami 自动管理逻辑冲突；
- member ID 文件未同步持久化；
- 不完整 WAL 被当作已初始化 member 重启；
- 旧版本 etcd 对异常恢复状态的容错有限。

恢复过程中最重要的原则是：

1. 先判断 quorum，再执行命令；
2. membership 请求超时后先查状态，绝不盲目重试；
3. 破坏性操作前必须制作并验证快照；
4. 一次只恢复或替换一个 member；
5. 只有 member ID、DB、WAL、term 和 index 同时正确，才算真正恢复完成。

当前 `etcd-cluster` 三成员集群已经恢复并稳定运行。
