---
title: "代理误拦内网 API 导致 Codex 请求失败：排查记录与通用方法"
description: "应用报网络错误，但 curl 打同一个地址完全正常。一次代理分流规则漏配把内网 API 请求送出国的完整排查过程，以及从中提炼的六步通用流程。"
date: "2026-08-06T14:56:37.753Z"
draft: false
sticky: false
heroImage: ''
showHeroImage: false
tags:
  - 网络排查
  - 代理
  - macOS
  - Codex
categories:
  - 故障排查
series: []
comments: true
sidebar:
  enable: true
  toc: true
  relatedPosts: true
---

# 代理误拦内网 API 导致 Codex 请求失败：排查记录与通用方法

> 一次真实故障的完整排查过程，以及从中提炼的通用排查流程。
> 症状模板：**应用报网络错误，但 `curl` 打同一个地址完全正常。**

---

## 1. 背景

### 1.1 故障现象

在 Codex 桌面界面（装了 Codex++ 增强）里发起对话，报错：

```text
ERROR: Reconnecting... 1/5 ... 5/5
ERROR: stream disconnected before completion:
        error sending request for url (https://oneapi.internal.example/v1/responses)
```

而在终端里直接 `curl` 同一个地址，正常返回（401，因为没带 key，但**连接是通的**）：

```text
http=401  connect=0.010s  ip=10.20.30.40
```

同一台机器、同一个地址、同一时间，一个通一个不通。此前一直正常，且没有改过任何应用配置。

### 1.2 涉及的四个组件

**「Codex++ 报错」这句话本身就是误导 —— Codex++ 主程序没有界面。**
搞不清这一点，就会在错误的地方找问题。四个组件的实际关系：

```text
┌─ Codex++.app（主程序，无界面）─┐
│  Rust 后台守护进程              │
│  LSUIElement = true            │
│  只链接 CoreFoundation +        │
│         SystemConfiguration    │      ┌─ ChatGPT.app（Codex 官方桌面版）─┐
│  无 AppKit / 无 WebKit         │ CDP  │  Electron 应用                   │
│  无菜单栏图标                   │═════>│  ★ 唯一有主界面的组件            │
│  helper 端口 127.0.0.1:57321   │:9229 │  调试端口 127.0.0.1:9229         │
│  ✗ 不发模型请求                 │      │  ✗ 自己不发模型请求               │
└────────────────────────────────┘      └────────────────┬─────────────────┘
         ▲                                               │ 派生子进程
         │ 同一份代码库、独立分发                          ▼
┌────────┴───────────────────────┐      ┌─ codex（CLI 二进制）─────────────┐
│ Codex++ 管理工具.app            │      │  Rust + reqwest 0.12.28          │
│  Tauri 2.11 + wry 0.55         │      │  ChatGPT.app/Contents/Resources/ │
│  AppKit + WebKit               │      │  以 app-server 模式常驻           │
│  LSUIElement = false（有窗口）  │      │  ★ 真正发出 HTTPS 请求            │
│  管理配置用，与故障无关          │      └────────────────┬─────────────────┘
└────────────────────────────────┘                       │ HTTPS
                                                         ▼
                                            https://oneapi.internal.example
                                                   /v1/responses
```

| 组件 | 有界面吗 | 技术栈 | 在故障中的角色 |
|---|---|---|---|
| **Codex++.app** 主程序 | **没有** | Rust，无 UI 框架 | 后台进程，把功能注入 ChatGPT.app 的页面。不发模型请求 |
| **Codex++ 管理工具.app** | 有独立窗口 | Tauri + WebKit | 配置管理入口，与本次故障无关 |
| **ChatGPT.app** | **有，就是你看到的那个界面** | Electron | 报错的显示位置；派生 codex CLI，自己不发模型请求 |
| **codex CLI** | 无（子进程） | Rust + reqwest | **真正的故障点**，所有 `/v1/responses` 都由它发出 |

关键事实：Codex++ 主程序通过 CDP（Chrome DevTools Protocol）连到 ChatGPT.app 的
`9229` 调试端口，用 `Page.addScriptToEvaluateOnNewDocument` 和 `Runtime.evaluate`
往对方页面里注入 JS。**所以你在屏幕上看到的「Codex++ 的界面」，
实质是 ChatGPT.app 的 Electron 窗口 + Codex++ 注入进去的 UI。**
Codex++ 自己一个像素都不画。

验证方法（不依赖源码）：

```bash
otool -L /Applications/Codex++.app/Contents/MacOS/CodexPlusPlus | grep -oE '/System/Library/Frameworks/[A-Za-z]+'
```

只有 CoreFoundation 和 SystemConfiguration —— 没有 AppKit，画不了界面。

```bash
nm -u /Applications/Codex++.app/Contents/MacOS/CodexPlusPlus | grep -cE 'NSStatusItem|NSWindow|WKWebView'
```

结果是 `0` —— 连菜单栏图标都没有。

进程树实测（`ps -eo pid,ppid,command`）：

```text
41332      1  /Applications/Codex++.app/Contents/MacOS/CodexPlusPlus
41335      1  /Applications/ChatGPT.app/Contents/MacOS/ChatGPT --remote-debugging-port=9229
41431  41335  /Applications/ChatGPT.app/Contents/Resources/codex ... app-server
```

Codex++ 和 ChatGPT.app 的 PPID 都是 `1`（launchd），是**两个独立应用**，
靠 CDP 通信而非父子关系；codex CLI 才是 ChatGPT.app 的子进程。

**这个区分直接决定排查方向。** 报错文字出现在 Codex++ 注入的 UI 里，
但请求既不是 Codex++ 发的，也不是 ChatGPT.app 发的 —— 是往下两层的 codex CLI 发的。
好消息是它能在终端里单独运行，这让第 6 步的单变量实验成为可能。

### 1.3 ClashX Meta 是什么，它在故障中做了什么

**ClashX Meta 是一个 macOS 上的代理客户端**（`com.metacubex.ClashX.meta` v1.4.35，
菜单栏应用），内核是 Mihomo / Clash.Meta v1.19.25。它的工作方式决定了这次故障：

1. **本地起一个代理服务器**，监听 `127.0.0.1:7892`（mixed-port，同时接受 HTTP/HTTPS/SOCKS）。
2. **改写 macOS 系统代理设置**，把系统的 HTTP/HTTPS/SOCKS 代理指向自己。
   这一步需要 root，由特权助手 `/Library/PrivilegedHelperTools/com.metacubex.ClashX.ProxyConfigHelper` 完成。
3. **按规则分流**：收到请求后，逐条匹配配置里的 `rules`，
   决定这条流量走直连（DIRECT）、还是转发给某个境外节点。
4. **暴露 REST API** 在 `127.0.0.1:9090`，可查询规则匹配结果和实时连接表 ——
   这是排查时最有用的取证入口（见第 5 步）。

它的核心价值是「分流」：国内流量直连、境外流量走代理。
但**分流的正确性完全依赖规则表**，而规则表里恰好没有公司内网域名的条目 ——
于是内网请求落到了 `MATCH` 兜底规则上，被当作「需要翻墙的流量」发给了境外节点。

这里有两套互不相干的「排除机制」，是本次故障的关键：

| 机制 | 由谁读取 | 本次状态 |
|---|---|---|
| **macOS 系统代理排除列表**（`ExceptionsList`） | 客户端自己（读了才生效） | 已含 `*.internal.example`，但 codex CLI 不读 |
| **Clash 自己的分流规则**（`rules`） | ClashX Meta 内核 | **没有** `internal.example` 的条目 → 落到兜底 |

第一道防线因为客户端不读而失效，第二道防线因为没配而不存在 —— 两层都漏了，故障才发生。

### 1.4 网络环境

| 项 | 值 |
|---|---|
| 目标 API | `oneapi.internal.example`（公司内网，解析到 `10.20.30.40`） |
| 系统代理 | 已开启，指向 `127.0.0.1:7892`（由 ClashX Meta 设置） |
| 代理软件 | ClashX Meta v1.4.35 / Mihomo 内核 v1.19.25 |
| 代理模式 | `rule`（按规则分流），兜底组 `🌵其它规则外` → `🚧Proxy` → 美国节点 |
| 系统代理排除列表 | 含 `*.internal.example` |
| shell 环境变量 | 无任何 proxy 变量 |

配置看起来是对的：内网域名明确写在了系统的代理排除列表里。但故障依然发生。

### 1.5 结论先行

**根因**：codex CLI（Rust/reqwest）**读取 macOS 系统代理设置，但不读取系统的代理排除列表**。
它只看到「用 127.0.0.1:7892」，完全忽略了「但 `internal.example` 要绕过」，
于是把内网 API 请求送进了 ClashX Meta；Clash 按兜底规则把它转发到境外节点；
境外节点无法访问 `10.x` 内网地址，TLS 握手失败；
reqwest 报 `error sending request for url`，上层重试 5 次后放弃，
最终在界面上（ChatGPT.app 的窗口 + Codex++ 注入的 UI）呈现为
`stream disconnected before completion`。

**curl 之所以能通**：macOS 上的 curl 根本不读系统代理，只认环境变量 ——
而 shell 里没有 proxy 变量，所以 curl 走的是直连。
**两者的差异不在应用逻辑，在「出口配置从哪里读」。**

---

## 2. 关键认知：不同客户端「发现代理」的方式完全不同

这是整类问题的根源，也是本次故障的核心机制。
同一台机器上，各个客户端对「我该不该走代理」的答案可以完全相反：

| 客户端 | 读环境变量 | 读系统代理设置 | 读系统排除列表 |
|---|---|---|---|
| curl (macOS) | ✅ | ❌ | — |
| **Rust / reqwest** | ✅ | ✅ | ❌ **本次故障主因** |
| Go net/http | ✅ | ❌ | — |
| Python requests | ✅ | ❌ | — |
| Node.js 原生 http | ❌ 默认不走代理 | ❌ | — |
| Electron / Chromium | 部分 | ✅ | ✅ |
| Java (JVM) | ❌ 需 `-D` 参数 | 需显式开启 | `nonProxyHosts` |

最危险的一行是 **Rust / reqwest**：读系统代理，但不读系统的代理排除列表。

本次故障的实证 —— 对 codex CLI 二进制做符号和字符串检查：

```bash
nm -u /Applications/ChatGPT.app/Contents/Resources/codex | grep -i SCDynamicStore
```

输出 `_SCDynamicStoreCopyProxies`，说明它会读系统代理。

```bash
for s in ExceptionsList ExcludeSimpleHostnames ProxyBypass; do
  echo "$s: $(strings -a /Applications/ChatGPT.app/Contents/Resources/codex | grep -cx "$s")"
done
```

三项全为 `0` —— 完全不读排除列表。

链接了读系统代理的 API，却没有任何一个排除列表相关的字符串。
**「拿走了代理地址，丢掉了绕过规则」** —— 一句话概括这个 bug 的性质。

对照之下，ChatGPT.app（Electron/Chromium 系）是**正确**读排除列表的。
所以如果只看「界面上报错了」，很容易误判为桌面应用的网络实现有问题 ——
恰恰相反，Electron 这层是对的，错的是它派生的那个 Rust 子进程。

顺带说明：Codex++ 主程序虽然也是 Rust + reqwest，也同样不读排除列表
（实测 `ExceptionsList` 字符串数为 0），但它只用 HTTP 访问本地端口和更新检查，
不发模型请求，所以在这次故障里不承担责任。

由此得到一条经验：
**curl 通不等于「网络没问题」，只等于「不走代理时没问题」。**
用 curl 验证连通性时，如果没显式指定代理，你验证的其实是直连路径。

---

## 3. 排查流程（通用）

按顺序走，每一步都能独立排除一大类原因。原则：**先定位差异在哪一层，再深入。**
每步都附本次故障的实际输出，方便对照。

### 3.1 第 1 步：确认失败发生在建连阶段

先看应用日志，区分「连不上」和「连上了但被拒绝」。

```bash
tail -50 <应用日志>
```

看到 HTTP 4xx/5xx，说明连接是通的，问题在鉴权、限流或格式 —— 本文不适用。
只有「连接根本没建立」才继续。

> 本次：`error sending request for url` 是 reqwest 在**发送阶段**失败的措辞，
> 连 HTTP 状态码都没拿到 —— 确认是建连问题。

常见报错措辞与运行时的对应关系：

| 报错 | 运行时 |
|---|---|
| `error sending request for url (...)` | Rust / reqwest |
| `stream disconnected before completion` | 流式接口被上层包装后的表现 |
| `SSL_ERROR_SYSCALL` / `SSL_connect` 失败 | OpenSSL / LibreSSL |
| `dial tcp ...: i/o timeout` | Go net/http |
| `ECONNRESET` / `socket hang up` | Node.js |

### 3.2 第 2 步：定位真正发出请求的进程

**桌面应用报错 ≠ 桌面应用发的请求。** 现代应用常是「GUI 壳 + CLI 内核」结构，
报错位置和故障位置可能相隔两层。

```bash
ps -eo pid,ppid,command | grep -iE '<应用名>' | grep -v grep
```

看 PPID 理清父子关系，找到那个真正持有网络连接的进程。

> 本次：报错文字出现在 Codex++ 注入的 UI 里，于是第一反应是查 Codex++。
> 但进程树显示 Codex++ 和 ChatGPT.app 都挂在 launchd 下（PPID=1），是两个独立应用；
> 真正发 HTTPS 请求的是 ChatGPT.app 的子进程 `Resources/codex`。
> 再加上 `otool -L` 证明 Codex++ 主程序连 AppKit 都没链接（根本没有界面），
> 「Codex++ 有问题」这个方向被彻底排除。
> **找到 codex CLI 之后排查才真正开始** —— 它能在终端里单独运行，可以做单变量实验。

如果找到的是 CLI 二进制，记下它的完整路径，后面第 6 步要用。

### 3.3 第 3 步：查机器上有没有代理

三个地方互不相干，任何一个都能生效，都要查：

```bash
env | grep -i proxy
```

```bash
scutil --proxy
```

```bash
grep -inE 'proxy' ~/.zshrc ~/.zprofile ~/.zshenv 2>/dev/null
```

`scutil --proxy` 是 macOS 专用，**最容易被忽略** —— 它反映系统设置里的代理，
GUI 应用和 Rust 程序会读它，而 shell 完全看不到。
Linux 上对应查 `/etc/environment`、`~/.curlrc`、`/etc/apt/apt.conf.d/`。

重点看输出里的 `ExceptionsList`。
**如果目标域名已在排除列表里却依然不通，基本可以锁定「客户端不读排除列表」。**

> 本次：`env | grep proxy` 为空，但 `scutil --proxy` 显示
> `HTTPSProxy: 127.0.0.1 / HTTPSPort: 7892`，且 `ExceptionsList` 含 `*.internal.example`。
> 配置是对的，故障却存在 —— 强烈指向客户端忽略了排除列表。

### 3.4 第 4 步：直连 vs 走代理，做对照实验

这是整个流程的核心。**同一个地址，两条路径，看差异。**

```bash
curl -o /dev/null --noproxy '*' -w 'direct: http=%{http_code} ip=%{remote_ip}\n' --max-time 15 https://<目标>
```

```bash
curl -o /dev/null -x http://127.0.0.1:<代理端口> -w 'proxy: http=%{http_code}\n' --max-time 20 https://<目标>
```

`%{remote_ip}` 很有价值：它告诉你实际连到了哪个 IP。
如果是 `10.x` / `172.16-31.x` / `192.168.x`，说明目标是内网服务，
那么走境外代理必然失败 —— 结论当场就出来了。

判读：

| 直连 | 走代理 | 结论 |
|---|---|---|
| ✅ | ❌ | **代理拦截了不该拦的流量** → 第 5 步 |
| ❌ | ✅ | 应用没用上代理 → 给应用配代理 |
| ❌ | ❌ | 目标本身不可达 → 查 DNS、VPN、服务状态 |
| ✅ | ✅ | 与代理无关 → 转查 TLS 证书、应用自身配置 |

> 本次：
>
> ```text
> direct: http=401  ip=10.20.30.40       ← 通，且确认是内网 IP
> proxy : LibreSSL SSL_connect: SSL_ERROR_SYSCALL   ← 握手失败
> ```
>
> 落在第一行：代理拦截了不该拦的流量。

### 3.5 第 5 步：让代理软件自己交代流量去了哪

先确认是哪个代理在监听：

```bash
lsof -nP -iTCP:<端口> -sTCP:LISTEN
```

```bash
ps aux | grep -iE 'clash|mihomo|surge|v2ray|xray|sing-box|trojan' | grep -v grep
```

`lsof` 有时因权限拿不到结果，用 `netstat -an | grep <端口>` 兜底确认端口在监听。

Clash 系（Clash / ClashX / Mihomo）自带 REST API，
能直接问出「这条请求被哪条规则匹配、送到了哪个节点」—— **这是最有力的证据**：

```bash
curl -s --noproxy '*' http://127.0.0.1:9090/version
```

发一个请求，然后立刻查连接表：

```bash
curl -s --noproxy '*' 'http://127.0.0.1:9090/connections' | python3 -c "import json,sys;[print(c['metadata'].get('host'), c.get('rule'), c.get('chains')) for c in json.load(sys.stdin).get('connections') or []]"
```

看 `rule` 和 `chains`。如果 `rule` 是 `Match`（兜底规则）而 `chains` 里出现境外节点，
说明这个域名没有专门的规则，被兜底策略带出国了。

> 本次实测输出：
>
> ```text
> host= oneapi.internal.example   rule= Match
> chains= ['⓪TJ.US 备用节点', '🚧Proxy', '🌵其它规则外']
> ```
>
> 内网域名被兜底规则送到了美国节点。美国节点访问 `10.20.30.40` —— 必然失败。

这正是「之前能用、现在不能用」的典型成因：**规则没变，兜底组的指向变了。**
机场订阅更新、手动切节点、自动测速切换，都会造成这个结果。

### 3.6 第 6 步：单变量证伪

不要停在「我觉得是代理问题」。做一次单变量实验，让结论不可反驳。
用第 2 步找到的 CLI 路径，同一条命令跑两次，只差一个环境变量：

```bash
env -u http_proxy -u https_proxy -u no_proxy <CLI 路径> <命令>
```

```bash
env no_proxy=<域名后缀> <CLI 路径> <命令>
```

> 本次实测（同一个二进制、同一份 config.toml，只差一个环境变量）：
>
> ```text
> A) 继承系统代理               → ERROR: Reconnecting... 1/5 ... 5/5
>                               → stream disconnected before completion
> B) no_proxy=internal.example  → codex 回复 "OK"，tokens used 13,460
> ```
>
> 至此根因确认。**这一步是排查的终点标志** ——
> 不是「找到一个合理解释」，而是「改这一个变量，故障就复现/消失」。

如果应用是纯 GUI 没有对应 CLI，退一步用系统代理开关做单变量：
关掉系统代理测一次，开着测一次。

> ⚠️ **`no_proxy` 的通配符陷阱**
>
> `no_proxy='*.example.com'` 在 curl 和 reqwest 里**无效**。
> 它们只做后缀匹配，不支持通配符。必须写 `no_proxy=example.com`。
>
> 这个坑很隐蔽：写法看起来对，行为却和没写一样（本次实测带星号的版本照样失败）。
> 而 macOS 系统设置的 `ExceptionsList` **要求**通配符写法。
> 两套语法不通用 —— 这本身就是很多「我明明配了排除」的根因。

---

## 4. 修复方案：三个层次

按作用范围从大到小排列。**优先改上游**，一次修复覆盖所有客户端。

### 4.1 方案 A：改代理规则（推荐）

在代理软件里为目标域名加一条直连规则。Clash 系语法：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT
```

必须加在 `rules` 列表**靠前**的位置 —— 规则自上而下首次匹配，
加在 `MATCH` 兜底之后等于没加。

优点：对所有客户端一次性生效，包括那些不读排除列表的。
注意：如果配置来自订阅链接，更新时会被覆盖。长期方案是用代理软件提供的
「自定义规则」入口（订阅之外的独立配置），而不是直接编辑订阅文件。

> 本次对应改动：在 `~/.config/clash.meta/<订阅>.yaml` 的 `rules:` 开头加
> `- DOMAIN-SUFFIX,internal.example,DIRECT`。

### 4.2 方案 B：改兜底策略组

如果内网/公司域名是走兜底规则出去的，把兜底组切回 `DIRECT`。
在 GUI 里点两下就行，最快，且不用碰配置文件。

代价：所有未匹配规则的流量都会直连。如果你依赖代理访问境外服务，
这会一并影响它们 —— 适合作为快速验证手段或临时措施。

> 本次对应：把 `🌵其它规则外` 从 `🚧Proxy` 切回 `DIRECT`。
> 这大概也是「之前能用、现在不能用」的直接触发点。

### 4.3 方案 C：给应用单独设 no_proxy

CLI 程序：

```bash
export no_proxy=example.com,another.com
```

macOS GUI 程序不继承 shell 环境，需要用 `launchctl`：

```bash
launchctl setenv no_proxy example.com
```

设置后必须**重启该应用**才生效（进程启动时才读环境变量）。

代价：`launchctl setenv` 是全局的，会影响之后启动的所有 GUI 应用。
撤销用 `launchctl unsetenv no_proxy`。

> 本次对应：设完之后要退出并重开 ChatGPT.app（不是 Codex++ ——
> 因为发请求的 codex CLI 是它的子进程，环境变量得由它传下去）。
> 这个细节再次说明第 2 步「定位真正发请求的进程」为什么重要。

---

## 5. 排除代理之后：下一批嫌疑人

如果第 4 步显示直连和走代理都失败，或都成功，问题在别处。按可能性排序：

**TLS 证书信任链。** 企业自签 CA 是高频原因，且同样有「curl 通、应用不通」的
特征 —— curl 用系统钥匙串，Rust 用 rustls 自带根证书库，Node 用自己的 CA bundle。

```bash
openssl s_client -connect <host>:443 -servername <host> </dev/null 2>&1 | grep -E 'Verify return|issuer='
```

修复通常是设 `SSL_CERT_FILE` / `NODE_EXTRA_CA_CERTS` / `REQUESTS_CA_BUNDLE`
指向企业 CA 证书。注意每个运行时认的变量名不同。

**DNS 污染或 fake-ip。** 很多代理软件默认开 `fake-ip` 模式，
返回 `198.18.x.x` 这类保留地址来接管流量。对内网域名是灾难。

```bash
dig +short <host>
```

如果拿到 `198.18.x` 段而真实服务在内网，就是 fake-ip 在作梗。
修复：把域名加入 `fake-ip-filter`。

**沙箱 / 网络权限。** 部分应用有「禁止网络访问」的沙箱开关，
容器里则要查网络模式和 DNS 配置。

**VPN 与代理冲突。** 访问内网需要 VPN，而代理软件的 TUN 模式抢走了路由表 ——
两者都开着反而都不通。试着只留一个。

**应用自身的代理配置。** 有些应用在配置文件里独立配代理，
优先级高于环境变量。翻一遍它的配置。

---

## 6. 附：用 mock 服务器切分「网络层 vs 格式层」

当报错同时可能是网络问题和 API 格式问题时（流式接口尤其常见），
起一个本地 mock 服务器指过去，能一刀切开两者：

- mock 能通 → 应用逻辑和格式处理没问题，故障在网络层（代理/TLS/DNS）
- mock 也不通 → 故障在应用的请求构造或响应解析

本次排查用的 mock 是一个零依赖的 OpenAI Responses API 实现，
用输入里的标记切换行为：

| 标记 | 行为 |
|---|---|
| `[[tool]]` | 返回 shell function_call 而不是纯文本 |
| `[[fail]]` | 返回 `response.failed` |
| `[[cut]]` | 流到一半主动断开 socket |
| `[[slow]]` | 每个 delta 之间停 1 秒 |

其中 `[[cut]]` 正是用来复现 `stream disconnected before completion` 这类症状的 ——
先确认应用在「服务端故意断流」时报的是同一句话，
再回头判断线上那次到底是网络断的还是格式解析崩的。

---

## 7. 速查表

一次跑完，拿到全景（先 `export H=<目标域名>`）：

```bash
echo "--- env ---"; env | grep -i proxy; echo "--- system ---"; scutil --proxy; echo "--- dns ---"; dig +short "$H"; echo "--- direct ---"; curl -sS -o /dev/null --noproxy '*' -w 'http=%{http_code} ip=%{remote_ip}\n' --max-time 10 "https://$H"
```

---

## 8. 方法论小结

剥离掉具体工具后，这次排查里真正起作用的思路：

**分清「报错的地方」和「出错的地方」。** 报错文字出现在 Codex++ 注入的 UI 里，
而 Codex++ 主程序连界面都没有 —— 那个窗口是 ChatGPT.app 的，请求则是
再往下一层的 codex CLI 发的。三者不分，就会在错误的代码库里找一整天。
GUI 壳 + CLI 内核、以及「注入式增强插件」，都是现代桌面应用的常见结构。

**先定位差异，再定位原因。** curl 通而应用不通，第一个问题不该是
「应用哪里坏了」，而是「这两个客户端有什么不同」。差异点就是根因所在的那一层。

**用工具自己的视角取证。** 猜「大概是被代理带出国了」和
从 Clash API 里读出 `chains = [美国节点]`，是完全不同强度的证据。
中间件几乎都提供自省接口，用它，别猜。

**单变量实验是终点。** 排查的结束标志不是「找到一个合理解释」，
而是「只改这一个变量，故障就复现/消失」。做不到这一步，说明还没定位到。
这也是为什么第 2 步找到那个可独立运行的 CLI 如此关键 —— 它让实验成为可能。

**看 IP 段能省很多步。** `10.x` / `172.16-31.x` / `192.168.x` 是内网，
`198.18.x` 是 fake-ip，`127.0.0.1` 是本地。目标 IP 的段位常常直接指出问题性质。

**「之前能用」是强线索。** 它把范围缩小到「最近变过的东西」。
配置文件没动过，那就是订阅更新了、节点切换了、系统升级了 —— 查变化，别查代码。

**不要漏掉系统级配置。** shell 里 `env | grep proxy` 空空如也，
不代表机器上没有代理。GUI 应用和 shell 活在两个不同的环境里。

**二进制本身就是证据。** 没有源码时，`nm -u` 看链接了哪些系统 API、
`strings` 看有没有某个配置项的字符串，足以判断一个程序「读不读某项配置」。
本次就是靠这个确认了 codex 读系统代理但不读排除列表。
