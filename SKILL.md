---
name: vpn-egress-skill
description: 帮 AI 规划并落地一套可用代理的通用技能：协议选型、VPS 服务端要素、传输层/出口层解耦、客户端编排、订阅生成、端到端校验与安全红线；内含可选专题「Cloudflare Worker + ProxyIP 多国出口」。General agent skill for planning and deploying a proxy: protocol choice, server-side essentials, transport/egress decoupling, client orchestration, subscription generation, verification and security; includes an optional CF Worker multi-country egress topic.
---

# 代理架设技能 / Proxy Setup Skill

## 0. 这个技能解决什么 / What this skill does

**中文**

从「一台海外 VPS」到「客户端能按业务需要选择出口」的完整方法论。AI 据此完成选型、部署、编排、校验、加固，而不是只套某一条现成中转链路。

核心判断框架：一条代理链路要同时满足两件相互独立的事——

1. **传输层**：从受限网络能稳定连出去，由代理协议负责。
2. **出口层**：落地 IP 不在目标服务封锁的地区，由出口节点负责。

绝大多数「连上了但用不了」的故障，坏的是第二层，不是第一层。

**English**

A methodology that takes you from "an overseas VPS" to "a client that picks the right egress per use". The AI uses it to choose, deploy, orchestrate, verify and harden — not just copy one existing relay chain.

Core framing: a chain satisfies two independent layers:

1. **Transport** — you can connect out of a restricted network, handled by the protocol.
2. **Egress** — the exit IP is not in a region the target blocks, handled by the exit node.

Most "it connects but doesn't work" failures are layer 2, not layer 1.

---

## 1. 总体分层 / Layers

**中文**

| 层 | 职责 | 典型实现 |
| --- | --- | --- |
| 传输层 | 稳定连出、抗封锁 | Reality / Hysteria2 / WS+TLS / AnyTLS / WARP |
| 出口层 | 落地地区达标 | VPS 直连、第二台落地机、中转出口（见专题 A） |
| 编排层 | 按业务选路、健康检查 | Clash/mihomo 策略组、分流规则、探测 URL |
| 客户端层 | 导入与兼容 | Clash Verge / sing-box / Shadowrocket 等订阅 |

**English**

| Layer | Job | Typical implementations |
| --- | --- | --- |
| Transport | Stable, censorship-resistant connect | Reality / Hysteria2 / WS+TLS / AnyTLS / WARP |
| Egress | Land in an allowed region | Direct VPS, a second landing host, relay (Topic A) |
| Orchestration | Per-business routing, health checks | Clash/mihomo groups, rules, probe URL |
| Client | Import and compatibility | Clash Verge / sing-box / Shadowrocket subscriptions |

---

## 2. 协议选型 / Protocol choice

**中文**

| 协议 | 抗封锁 | 性能 | 适用场景 | 备注 |
| --- | --- | --- | --- | --- |
| VLESS + Reality + Vision | 强 | 高 | 主力直连，伪装成对真实大站的访问 | 需 Reality 密钥对、shortId |
| Hysteria2 | 强（UDP/QUIC） | 高，弱网优 | 限速/丢包线路 | 密码 + 可选 obfs |
| VLESS + WS + TLS | 中 | 中 | 套 CDF / 隧道回源，443 复用 | 配边缘域名与证书 |
| AnyTLS | 中 | 中 | 较新内核兜底 | 客户端需较新内核 |
| WARP（MASQUE/WireGuard） | — | 中 | 兜底出口、本地辅助组件 | 独立注册身份，非自建落地 |

**客户端兼容矩阵**（选内核前先核对）：

| 协议 | mihomo / Clash Verge Rev | sing-box | Shadowrocket | 原版 Clash Premium |
| --- | --- | --- | --- | --- |
| VLESS + Reality + Vision | ✅ | ✅ | ✅ | ❌ |
| VLESS + WS + TLS | ✅ | ✅ | ✅ | ✅ |
| Hysteria2 | ✅ | ✅ | ✅ | ❌ |
| AnyTLS | ✅（较新内核） | ✅ | ✅ | ❌ |

**English**

| Protocol | Censorship resistance | Speed | Use case | Notes |
| --- | --- | --- | --- | --- |
| VLESS + Reality + Vision | Strong | High | Main direct link, camouflaged as a real site | Needs keypair + shortId |
| Hysteria2 | Strong (UDP/QUIC) | High, weak-network friendly | Throttled/lossy links | Password + optional obfs |
| VLESS + WS + TLS | Medium | Medium | Behind CDN / tunnel return, 443 reuse | Edge domain + cert |
| AnyTLS | Medium | Medium | Recent-core fallback | Needs recent client core |
| WARP (MASQUE/WireGuard) | — | Medium | Fallback egress, local helper | Separate identity, self-hosted landing |

Client compatibility matrix:

| Protocol | mihomo / Clash Verge Rev | sing-box | Shadowrocket | Vanilla Clash Premium |
| --- | --- | --- | --- | --- |
| VLESS + Reality + Vision | ✅ | ✅ | ✅ | ❌ |
| VLESS + WS + TLS | ✅ | ✅ | ✅ | ✅ |
| Hysteria2 | ✅ | ✅ | ✅ | ❌ |
| AnyTLS | ✅ (recent core) | ✅ | ✅ | ❌ |

---

## 3. VPS 服务端要素 / Server-side essentials

**中文**

- **机器选型**：地区要匹配目标业务（访问美国站选美西/美东，访问流媒体看解锁）；优先 KVM 虚拟化、原生非广播 IP；带宽按并发连接估，1–2 GB 内存批量探测要串行/分批，避免并发实例 OOM。
- **架构自适应**：按 `uname -m` 选 amd64/arm64 二进制；下载对应 release 资产，不要在 ARM 机上套 x86 包。
- **部署形态**：默认二进制 + systemd 常驻（`Restart=on-failure` / KeepAlive，开机自启，日志走 journald）；Docker 仅在需要隔离/一键迁移时用，注意端口映射与回环回源不能丢。
- **端口规划**：各协议端口固定，写入防火墙与客户端模板；CDN/隧道回源走 127.0.0.1 本地端口。
- **TLS 证书**：正规证书用于对外域名；自签证书可用于内部中转，客户端 `skip-cert-verify`。
- **防火墙 / 安全组**：脚本只管本机 ufw/iptables；云厂商安全组需控制台另放端口。
- **凭据**：UUID、密码、Reality 密钥对、shortId 留空由脚本随机生成，部署结尾回显；**不写进仓库、不写进客户端明文模板以外的地方**。

**English**

- **Box selection**: match the region to the target service (US sites → US west/east, streaming → unlocked regions); prefer KVM virtualization and native (not shared) IP; size bandwidth to concurrency; on 1–2 GB, probe in batches/serial to avoid OOM.
- **Arch**: pick amd64/arm64 binaries by `uname -m`; download the matching release asset — don't install an x86 package on an ARM box.
- **Packaging**: default to binary + systemd persistence (restart policy, boot autostart, journald logs); Docker only when isolation/portability matters, and keep port mapping and loopback return intact.
- **Ports**: fixed per protocol, mirrored in firewall and client templates; CDN/tunnel return uses 127.0.0.1.
- **TLS cert**: real cert for public domains; self-signed is fine for internal relay, client sets `skip-cert-verify`.
- **Firewall / SG**: scripts handle local ufw/iptables; cloud security groups are opened in the console.
- **Credentials**: UUID, passwords, Reality keypair, shortId are generated randomly and echoed at the end; never committed to the repo.

---

## 4. 传输层 / 出口层解耦 / Transport vs egress

**中文**

典型症状：香港 VPS 的 Reality 秒连、YouTube 流畅，但 `chatgpt.com` 稳定 403。这不是线路坏了，是落地 IP 段被目标封锁。

判定顺序：
1. 客户端能握手、能开普通站点 → 传输层正常；
2. 目标业务站按地区 403/401 → 出口层问题；
3. 换出口节点 / 换落地地区，**不要**回头改协议或重传传输层。

出口选择与客户端内核无关；换内核不改变选路逻辑。

**English**

Classic symptom: a HK VPS connects instantly over Reality, YouTube is smooth, yet `chatgpt.com` returns a hard 403. The line is fine; the exit range is blocked.

Diagnose in order:
1. Handshake works, ordinary sites open → transport OK;
2. Target business site returns regional 403/401 → egress problem;
3. Swap exit node / landing region; **don't** touch the protocol or transport.

Egress choice is independent of client core; switching cores does not change routing.

---

## 5. 客户端编排 / Client orchestration

**中文**

策略组类型：
- `select`：手动固定；
- `url-test`：按延迟自动挑；
- `fallback`：连不上自动跳下一条，用于业务出口。

探测目标分层（避免把外部站点波动算到节点头上）：
- **业务出口组**：探测目标对齐业务域名，如 GPT 链路探 `https://chatgpt.com/`、Muse 链路探 `https://muse.ai`；
- **聚合 / 池组**：用轻量 204，如 `https://cp.cloudflare.com/generate_204`。

判死容错：`max-failed-times` 连续失败满阈值才摘除，不是一次超时就切；阈值越小切换越激进。

分流规则要点：
- 苹果 APNs / 服务网段、测速进程、下载测速域名、代理守护进程握手流量置顶直连；
- 目标业务域走对应出口组。

**组内节点的回源后端要一致**：上游动态优选池（provider）里的节点，即使 `server` 也是 CF 边缘 IP，其 UUID/SNI/Host/WS 路径回源到的是上游后端；不能只看 `server` 表象就混进某地区出口组——混进来等于把流量送到另一套后端。地区组里的隧道形态静态节点，应沿用自有隧道的 UUID/SNI/Host/path，只换边缘入口 IP。上游池节点单独放一个兜底组，按需引用。

**客户端与订阅格式**（协议兼容之外，还要选对格式）：

| 格式 | 适用客户端 | 特点 |
| --- | --- | --- |
| Clash / mihomo YAML | Clash Verge Rev、FlClash、mihomo 系 | 策略组/规则/探测表达力最强，桌面与 Android 主流 |
| sing-box JSON | sing-box 内核各端 | 协议覆盖新（AnyTLS 等），组编排弱于 Clash |
| Shadowrocket URI | Shadowrocket（iOS） | 单节点链接便捷，订阅仍以 YAML/JSON 下发 |

- 同一套节点可生成多种格式；先确定主力客户端内核，再按其兼容矩阵选协议（见 §2）。
- iOS 端无本地辅助进程，编排链路上不要引用本机 socks5/http 节点。

**English**

Group types:
- `select`: manual pin;
- `url-test`: fastest by latency;
- `fallback`: drop to next when unreachable, for business egress.

Probe targets by layer:
- **Business egress groups**: probe the business domain (GPT → `https://chatgpt.com/`, Muse → `https://muse.ai`);
- **Aggregation / pool groups**: light 204, e.g. `https://cp.cloudflare.com/generate_204`.

Failure tolerance: `max-failed-times` removes a node only after consecutive failures; lower threshold = more aggressive failover.

Rules:
- APNs/network ranges, speed-test processes, download-test domains, proxy daemon handshakes go DIRECT on top;
- business domains route to their egress group.

**Nodes in a group must share the same egress backend**: nodes from an upstream dynamic pool (provider) may also show a CF edge IP as `server`, but their UUID/SNI/Host/WS path egresses to the upstream backend. Don't mix them into a regional egress group just because the `server` looks alike — that sends traffic to a different backend. Tunnel-style static nodes in a regional group keep the own-tunnel UUID/SNI/Host/path and only swap the edge entry IP. Keep upstream pool nodes in their own fallback group, referenced on demand.

**Client & subscription formats** (beyond protocol compatibility):

| Format | Clients | Notes |
| --- | --- | --- |
| Clash / mihomo YAML | Clash Verge Rev, FlClash, mihomo | Strongest groups/rules/probes; mainstream on desktop and Android |
| sing-box JSON | sing-box clients | Newer protocol support (AnyTLS etc.), weaker group orchestration than Clash |
| Shadowrocket URI | Shadowrocket (iOS) | Convenient single-node links; subscriptions still come as YAML/JSON |

- One node set can be emitted in several formats; fix the main client core first, then pick protocols by the §2 matrix.
- On iOS there are no local helper processes — don't reference a local socks5/http node in the chain.

---

## 6. 订阅生成 / Subscription generation

**中文**

- 产出 Clash/mihomo 或 sing-box 通用 YAML，节点与端口在服务端、客户端两端对齐。
- 端口从同一份节点列表按起始端口自动排布，不靠手改两套。
- 订阅端点暴露公网时，路径放一段随机串做鉴权；钥匙用常量时间比较 + 错误限流。
- **永远改生成脚本，不改订阅产物**；有定时任务重跑生成器，手改产物会被还原。

**English**

- Emit Clash/mihomo or sing-box YAML; nodes and ports align on both server and client.
- Ports derive from one node list by a base port, not two hand-maintained sets.
- Exposed endpoints use a random path string; keys compared in constant time with failure throttling.
- **Always edit the generator, never the output**; a timer regenerates it and reverts manual edits.

---

## 7. 端到端校验 / Verification

**中文**

逐层定位故障，命令集见 `docs/verification.md`：
1. 服务端可达；
2. 节点握手成功；
3. 出口 IP / 归属地区正确；
4. 目标业务站 200，不再返回地区封锁页。

本机客户端处于 TUN/全局模式时，本机 `curl --interface` 结果会被劫持到 utun，**要到 VPS 侧测**。

**排查决策顺序**（先判层，再动手，避免改错层）：

1. **端口不通 / 连不上**：先查服务端 systemd 状态、本机 ufw/iptables、云厂商安全组；都放行后再看协议本身。
2. **握手失败 / 内核报错**：传输层或客户端内核不支持该协议（对照 §2 兼容矩阵），不是出口问题。
3. **域名解析到假 IP、全部超时**：DNS 污染，走 VPS relay 或 `--resolve` 到真实 CF IP（见专题 A）。
4. **握手通、普通站正常，业务站 403/401**：出口层被封，换出口节点/地区，不要回头改协议或重传。
5. **订阅里节点 / 策略组没变**：手改了产物，改生成脚本并重跑（见 §6）。

**English**

Localize layer by layer; commands in `docs/verification.md`:
1. server reachable;
2. node handshake succeeds;
3. exit IP / region correct;
4. target returns 200, no block page.

With the client in TUN/global mode, local `curl --interface` is hijacked into the utun — test from the VPS side.

**Troubleshooting decision order** (identify the layer first, don't fix the wrong one):

1. **Port unreachable / can't connect**: check server systemd status, local ufw/iptables, cloud security group; only then look at the protocol.
2. **Handshake fails / core error**: transport layer or client core doesn't support the protocol (§2 matrix) — not an egress problem.
3. **Domain resolves to a fake IP, all timeout**: DNS poisoning; use the VPS relay or `--resolve` to the real CF IP (Topic A).
4. **Handshake OK, ordinary sites work, business site 403/401**: egress blocked — swap exit node/region, don't touch the protocol.
5. **Nodes/groups unchanged in subscription**: output was edited by hand; fix the generator and re-run (§6).

---

## 8. 安全红线 / Security red lines

- 真实 IP、UUID、密码、私钥、订阅 token、隧道域名、SSH 私钥路径**不得**提交仓库；脚本全部经参数 / 环境变量注入。
- Cloudflare / 面板 Token 用完即删，或最小权限 + 过期时间。
- 出口 IP 池是耗材，会持续失效，定期重跑探测、换掉死节点。
- 订阅链接不要贴到公开群/仓库；旧 token 作废后立即轮换。

**English**

- Never commit real IPs, UUIDs, passwords, private keys, subscription tokens, tunnel domains, SSH key paths; scripts take them via args/env.
- Scoped/short-lived CF or panel tokens; delete after use.
- Egress IP pools decay — re-probe periodically and drop failures.
- Don't share subscription links publicly; rotate old tokens immediately.

---

# 专题 A：Cloudflare Worker + ProxyIP 多国出口 / Topic A: CF Worker multi-country egress

> 可选进阶方案：当直连 VPS 的落地地区被封，借 Cloudflare 全球网络落到别的国家。以下脚本与坑点只属于本专题。
> Optional advanced topic: ride Cloudflare's global network into another country when the direct VPS region is blocked. The scripts and pitfalls below belong to this topic only.

## A.1 机制 / Mechanism

**中文**

1. **Worker 是跑在 CF 边缘的 JS**，自身出口是 Cloudflare IP，目标一眼认出是数据中心段。
2. **ProxyIP 机制**：Worker 不直连目标，而是用 WebSocket 连到一个 ProxyIP 代转；**出口国家 = ProxyIP 所在国家**。
3. **path 覆盖出口**：节点 WS path 写成 `/proxyip=1.2.3.4:443?ed=2560`，这条连接就用指定 ProxyIP；**一个 Worker 可出多个国家，不必开多个 Worker**。

```
client → VPS (reality/hy2) → Worker (CF edge) → WS → ProxyIP (country X) → target
```

**English**

1. A Worker is JS on a CF edge node; its own outbound is a Cloudflare IP, recognized as datacenter range.
2. **ProxyIP**: the Worker opens a WS to a ProxyIP that relays; **exit country = ProxyIP country**.
3. **Path override**: WS path `/proxyip=1.2.3.4:443?ed=2560` pins that connection; **one Worker serves many countries**.

```
client → VPS (reality/hy2) → Worker (CF edge) → WS → ProxyIP (country X) → target
```

## A.2 为什么需要中转层 / Why a relay layer

**中文**

直连 `<worker>.<subdomain>.workers.dev` 在 DNS 被污染的网络里会解析到假 IP（实测可出 `50.117.117.42`），全部超时；用 `--resolve` 强制真实 CF IP 立刻 200。所以必须让一台 DNS 干净的机器（VPS）去连 Worker：`本地 → VPS（IP 直连，不走域名解析）→ Worker → ProxyIP`。

判定：同一 URL 分别测「走域名」和「`--resolve` 强制真 IP」，前者失败后者成功，即 DNS 污染。

**English**

Connecting straight to `<worker>.<subdomain>.workers.dev` fails on a poisoned resolver (fake IP such as `50.117.117.42`, all timeout); `--resolve` to the real CF IP returns 200 instantly. A clean-DNS machine (the VPS) must reach the Worker: `client → VPS (raw IP) → Worker → ProxyIP`.

Diagnostic: hostname fails, `--resolve` succeeds ⇒ DNS poisoning.

## A.3 凭据与变量 / Variables

| 变量 | 含义 | 来源 | 填到哪里 |
| --- | --- | --- | --- |
| `ACCOUNT_ID` | CF 账号 ID | CF 控制台概览 | Worker 绑定 curl |
| `CF_TOKEN` | Workers Scripts: Edit token | CF → API Tokens | 同上 |
| `WORKER` | Worker 域名 | 部署后生成 | probe / relay / sub |
| `UUID` | VLESS 识别码 | `cat /proc/sys/kernel/random/uuid` | Worker 绑定、relay、订阅 |
| `PROXYIP` | 可用出口 IP | 探测脚本 `gpt=200` 结果 | Worker 绑定 |
| `CF_HOST` | 直连用 CF 边缘 IP | 如 `104.21.3.31`，VPS 侧可省 | probe / relay |
| `PORT_BASE` | relay 起始端口 | 默认 20001；第 i 国 = base + i | setup-relay / gen-sub 一致 |

## A.4 部署 Worker 与绑定 / Deploy & bind

**中文**

用 edgetunnel 类脚本（`cmliu/edgetunnel`）上传为 Worker，记下域名。绑定 UUID/PROXYIP 最容易卡住：**JSON body 会返回 10405**，必须用 `PATCH` + `multipart/form-data`，表单字段名 `settings`，值是完整 bindings JSON 字符串。

```bash
curl -X PATCH \
  "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$WORKER/settings" \
  -H "Authorization: Bearer $CF_TOKEN" \
  -F 'settings={"bindings":[
        {"type":"plain_text","name":"UUID","text":"'"$UUID"'"},
        {"type":"plain_text","name":"PROXYIP","text":"'"$PROXYIP_LIST"'"}
      ]}'
```

- `PROXYIP` 多值分隔符逗号/空格/换行/引号均可；
- **一旦设置 PROXYIP，内置默认反代池不再兜底**；
- 漏写 `UUID` 会被一起冲掉，两个 binding 都要带。

**English**

Upload an edgetunnel-style script as a Worker. Binding trips everyone: **JSON body returns 10405**; use `PATCH` + `multipart/form-data`, field `settings`, value = full bindings JSON string (curl above).

- `PROXYIP` accepts comma/space/newline/quotes;
- **once PROXYIP is set, the built-in fallback pool is disabled**;
- omitting `UUID` wipes it — send both.

## A.5 探测 ProxyIP / Probe ProxyIPs

**中文**

公开列表标注的国家**不可信**，出口会漂移（标注 SG 漂到 HKG、标注 CA 接入后变 YUL 都实测过）。每个候选实测三值：`loc`（国家）、`colo`（机房）、`chatgpt` 状态码；只有 `gpt=200` 可用，**复测 2–3 次**确认不漂移。用 `scripts/probe-proxyip.sh` 批量测。

**English**

Labels drift (SG→HKG, CA→YUL observed). Measure `loc` + `colo` + `chatgpt` status; only `gpt=200` counts, re-test 2–3 times. Use `scripts/probe-proxyip.sh`.

## A.6 部署 relay 层 / Deploy relay

**中文**

VPS 上用 sing-box 起 N 个 vless inbound（一端口一个），各路由到独立 outbound，都指向同一 Worker，区别只在 path 的 `proxyip=`。

- inbound 用 TLS，自签证书即可，客户端 `skip-cert-verify`；
- **不要一个 inbound + 多 outbound 靠规则切换**——客户端选不到；必须「一端口 = 一国家」，靠端口选国家；
- 小内存机器串行/分批，并发十几个实例会 OOM。

用 `scripts/setup-relay.sh` 生成配置。

**English**

Run N vless inbounds (one port each) in sing-box; each routes to its own outbound to the same Worker, differing only in `proxyip=` path.

- TLS inbound, self-signed cert fine, `skip-cert-verify`;
- **never one inbound + several outbounds with rules** — the client can't choose; enforce "one port = one country";
- serialize on small boxes; concurrent instances OOM.

Use `scripts/setup-relay.sh`.

## A.7 生成订阅 / Generate subscription

`scripts/gen-sub.sh` 合并基础线路 + relay 线路，带三个策略组：`手动选择`(select)、`自动选择`(url-test)、`GPT 专用`(fallback，探测 URL 直接用 `https://chatgpt.com/`，目标站点本身做健康检查)。

## A.8 配套脚本 / Scripts

| 脚本 | 作用 |
| --- | --- |
| `scripts/probe-proxyip.sh` | 批量测 ProxyIP 出口国家与可达性，支持复测轮数，结尾汇总 `gpt=200` 清单 |
| `scripts/setup-relay.sh` | 生成「一端口 = 一国家」的 sing-box relay 配置（自签证书、systemd 安装） |
| `scripts/gen-sub.sh` | 生成 Clash/sing-box 订阅，端口从 NODES/PORT_BASE 自动对齐 |

## A.9 并入主体系 / Join the main setup

1. relay 节点加入业务出口组（`fallback`，探测 URL 对齐业务域名）；
2. 组内顺序：直连 VPS 出口优先，再加 relay 多国出口；relay 按可用度排序；
3. 不要把 relay 混进轻量聚合组；
4. 主体系引用的 relay 端口必须与 `PORT_BASE` 顺序一致；
5. 节点回写主订阅生成脚本，不手改产物。

---

## 9. 故障对照表 / Failure table

| 现象 | 最可能原因 | 处理 |
| --- | --- | --- |
| 所有节点 `000` 超时 | 本地 DNS 污染 | 走 VPS relay，不直连 Worker 域名（专题 A） |
| 能连但业务站 403 | 出口在封锁地区（HK/SG 漂移） | 换出口节点，实测 `loc` 后采纳 |
| 改 Worker 绑定报 10405 | 用了 JSON body | 改 `PATCH` + `multipart/form-data`，字段 `settings` |
| 两条 relay 出口重复 | ProxyIP 漂移 | 复测 `loc`，换 IP |
| 订阅改完几分钟被还原 | 有 timer 重跑生成脚本 | 改生成脚本，不改产物 |
| 本机测速全部异常 | TUN 全劫持，`--interface` 无效 | 到 VPS 侧测，或临时断开客户端 |
| 探测时 SSH 断开 | 并发实例过多 OOM | 分批，每批 ≤4 |

## 10. 环境兼容坑 / Environment pitfalls

- **CentOS 7 的 python3 是 3.6**，不支持 `capture_output=True`；改用 `stdout=PIPE, stderr=PIPE`。
- **macOS 没有 `timeout` 命令**，用 `curl --max-time` 或 `gtimeout`。
- TUN 全局模式下 `curl --interface en0` 失真，流量仍被劫持进 utun。
- 单 Worker 免费额度 10 万请求/天，个人用量足够；不必为多出口开多个 Worker。
- `proxyip.<country>.cmliussss.net` 解析真实国家 IP（可用）；`<country>.proxyip.cmliussss.net` 解析的全是 CF 自身 IP（不可用）。

## 11. 专题参考资料 / Topic references

- edgetunnel 上游：`cmliu/edgetunnel`
- 端到端命令集：`docs/verification.md`
- 踩坑详录：`docs/pitfalls.md`
- 8 国样例：`examples/`
