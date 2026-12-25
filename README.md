# 代理架设技能 / Proxy Setup Skill

**帮 AI 规划并落地一套可用代理：协议选型、VPS 服务端要素、传输层/出口层解耦、客户端编排、订阅生成、端到端校验与安全红线。** 仓库内含一个可选进阶专题「Cloudflare Worker + ProxyIP 多国出口」。

**A general skill for planning and deploying a proxy: protocol choice, server-side essentials, transport/egress decoupling, client orchestration, subscription generation, verification and security. It includes an optional CF Worker multi-country egress topic.**

---

## 它解决什么 / What it solves

自建代理通常只解决「能不能连出去」。但链路要分两层看：

- **传输层**：从受限网络稳定连出（Reality / Hysteria2 / WS+TLS / AnyTLS）；
- **出口层**：落地 IP 不在目标服务封锁的地区。

「连上了但目标站点 403」大多是出口层问题，不是传输层。本仓库给 AI 一套从选型到校验的通用方法论；CF Worker 多国出口只是其中一种可选落地方式（专题 A）。

A self-hosted proxy usually solves only "can I connect". Split it into two layers: transport (connect out) and egress (allowed exit region). "Connected but 403" is usually the egress layer. This repo gives a general methodology; the CF Worker egress chain is one optional way to do it (Topic A).

```
client → 传输层(自有 VPS 协议) → 出口层(直连 / 落地机 / 中转专题A) → 目标站点
```

---

## 仓库结构 / Layout

```
.
├── SKILL.md                    # 完整方法论，中英双语 / full methodology, bilingual
├── README.md
├── scripts/                     # 专题 A 配套脚本（CF Worker 出口）/ Topic-A scripts
│   ├── probe-proxyip.sh        # 批量测 ProxyIP 出口国家与可达性（复测轮数）
│   ├── setup-relay.sh          # 生成「一端口 = 一国家」的 sing-box relay 配置（自签证书）
│   └── gen-sub.sh              # 生成 Clash/sing-box 订阅（端口随 NODES 自动对齐）
├── docs/
│   ├── pitfalls.md             # 踩过的坑，逐条对照 / observed pitfalls
│   └── verification.md        # 端到端验证命令集 / end-to-end verification
└── examples/                   # 专题 A 的 8 国样例 / Topic-A 8-country samples
```

---

## 通用主线（与具体出口方案无关）/ Mainline (transport-agnostic)

1. **协议选型**：Reality / Hysteria2 / WS+TLS / AnyTLS / WARP 的取舍与客户端兼容矩阵，见 SKILL.md §2。
2. **机器与服务端要素**：VPS 地区/原生 IP/架构选型、二进制 vs Docker、systemd 常驻、端口规划、TLS 证书、防火墙/安全组、凭据随机生成不落盘，见 §3。
3. **分层解耦**：区分传输故障与出口故障，避免改错层，见 §4。
4. **客户端编排与格式**：select / url-test / fallback 组、探测目标分层、判死阈值、分流直连规则；Clash YAML / sing-box JSON / Shadowrocket URI 的适用与兼容，见 §5。
5. **订阅生成**：两端端口对齐、随机路径鉴权、改生成脚本不改产物，见 §6。
6. **端到端校验与排查**：逐层探活 → 出口 IP/地区 → 业务终验；不通/握手失败/DNS 污染/403/订阅未变的决策顺序，见 §7 与 `docs/verification.md`。
7. **安全红线**：凭据不入库、token 最小权限、出口池耗材定期复测，见 §8。

---

## 专题 A：CF Worker + ProxyIP 多国出口 / Topic A: CF Worker egress

当直连 VPS 落地地区被封，借 Cloudflare 全球网络落到别的国家。脚本用法：

### A.1 探测 ProxyIP / Probe

```bash
WORKER=myapp.example.workers.dev \
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
ROUNDS=3 \
  ./scripts/probe-proxyip.sh 45.63.62.4 8.219.185.66 45.38.190.39
```

输出形如：

```
45.63.62.4|loc=US|colo=LAX|gpt=200
8.219.185.66|loc=SG|colo=SIN|gpt=200
=== USABLE (gpt=200) ===
45.63.62.4
```

只有 `gpt=200` 的才能用；`ROUNDS` 默认 1，建议 2–3 次确认出口不漂移。

### A.2 部署 relay / Deploy relay

```bash
WORKER=myapp.example.workers.dev \
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
NODES="us:45.63.62.4 sg:8.219.185.66 de:45.38.190.39" \
INSTALL=1 \
  ./scripts/setup-relay.sh
```

每个国家占一个端口，客户端靠端口选国家。

### A.3 生成订阅 / Subscription

```bash
VPS_IP=1.2.3.4 UUID=xxxxxxxx-... OUT=./sub.yaml \
NODES="us:45.63.62.4 jp:8.219.185.66 sg:45.38.190.39" \
  ./scripts/gen-sub.sh
```

也可在脚本顶部 CONFIG 区手写 `RELAYS=( "CC|PORT|中文|English" )` 覆盖默认生成。

---

## 前置条件 / Prerequisites

**通用**：
- 一台海外 VPS，已有可用协议 / An overseas VPS with a working protocol。

**专题 A 额外需要**：
- Cloudflare 账号 + 已启用的 `workers.dev` 子域；
- Cloudflare API Token，权限 **Workers Scripts: Edit**；
- Worker 侧使用 [edgetunnel](https://github.com/cmliu/edgetunnel) 一类脚本。

---

## 为什么不用多个 Worker / Why not multiple Workers

节点 path 里可直接带 `proxyip=1.2.3.4:443` 按连接覆盖出口，**一个 Worker 就能出多个国家**，多开 Worker 只增加维护面。

A node's WS path can carry `proxyip=1.2.3.4:443` to override egress per connection; **one Worker serves many countries**.

---

## 安全提示 / Security

- 所有脚本通过参数或环境变量接收凭据，**不含任何真实 IP、UUID 或密码**；
- Cloudflare API Token 用完即删，或限定权限 + 过期时间；
- ProxyIP 池是耗材，持续失效，定期重跑探测；
- 订阅端点暴露公网时，路径放随机串。

---

## License

MIT
