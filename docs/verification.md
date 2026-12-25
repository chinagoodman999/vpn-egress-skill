# 端到端验证命令集 / End-to-end verification

按链路顺序逐层验证，定位是哪一层坏了。变量占位：`WORKER`、`UUID`、`RELAY_PORT`、`CF_HOST`、`PROXYIP`。

第 1–4 节为**专题 A**（CF Worker + ProxyIP 出口）链路；第 5–6 节订阅与业务终验通用。

Verify layer by layer along the chain. Sections 1–4 are Topic A (CF Worker egress); sections 5–6 are generic subscription/business checks. Placeholders: `WORKER`, `UUID`, `RELAY_PORT`, `CF_HOST`, `PROXYIP`.

---

## 0. 变量准备 / Set variables

```bash
export WORKER="<name>.<subdomain>.workers.dev"
export UUID="00000000-0000-0000-0000-000000000000"
export CF_HOST="104.21.3.31"
```

---

## 1. Worker 可达性 / Worker reachability

**在 VPS 上跑**（不经过本地客户端，避免本地 TUN 污染结果）。
Run on the VPS, not via the local client, to avoid TUN interference.

```bash
# 走域名
curl -o /dev/null -w 'hostname: %{http_code}\n' "https://$WORKER/"

# 走 --resolve 强制真 CF IP（对比判断是否 DNS 污染）
curl -o /dev/null -w 'resolve:  %{http_code}\n' --resolve "$WORKER:443:$CF_HOST" "https://$WORKER/"
```

**通过标准 / Pass**：两条都 200。域名失败、`--resolve` 成功 ⇒ 本地/本机 DNS 污染，必须走 relay，不要直连 Worker 域名。
Both 200. Hostname fails but resolve succeeds ⇒ DNS poisoning; use the relay, never the Worker domain directly.

---

## 2. ProxyIP 候选实测 / Probe a candidate ProxyIP

**在 VPS 上用探测脚本批量测**，候选 IP 一个一行或作为参数传入：
Batch-probe on the VPS:

```bash
WORKER="$WORKER" UUID="$UUID" CF_HOST="$CF_HOST" ROUNDS=3 BATCH=4 \
  bash scripts/probe-proxyip.sh \
  proxyip.us.cmliussss.net proxyip.jp.cmliussss.net proxyip.sg.cmliussss.net
```

**通过标准 / Pass**：输出里 `gpt=200`，且 `loc` 符合目标国家；结尾 `USABLE` 清单列出的 IP 才进 `PROXYIP`。
Usable only when `gpt=200` and `loc` matches; only IPs in the final `USABLE` list go into `PROXYIP`.

---

## 3. Worker 绑定是否生效 / Binding applied

确认 `UUID` 与 `PROXYIP` 已写进 Worker（漏写会被一起冲掉）：
Confirm both bindings are present (omitting one wipes it):

```bash
curl -s "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$WORKER/settings" \
  -H "Authorization: Bearer $CF_TOKEN" | python3 -m json.tool | grep -E '"name"|"text"'
```

**通过标准 / Pass**：能看到 `UUID` 与 `PROXYIP` 两个 binding，值与预期一致。
Both `UUID` and `PROXYIP` bindings present with the expected values.

---

## 4. relay 端口落地国家 / Relay exit country

每个 relay 端口对应一个国家，逐个验证：
One port per country; check each:

```bash
# 经 relay 端口看出口国家与机房
curl -s -x socks5h://127.0.0.1:$RELAY_PORT https://www.cloudflare.com/cdn-cgi/trace | grep -E '^(loc|colo|ip)='

# 该出口能否开 ChatGPT（200 可用；403/401 即地区封锁）
curl -s -o /dev/null -w 'chatgpt: %{http_code}\n' \
  -x socks5h://127.0.0.1:$RELAY_PORT https://chatgpt.com/
```

**通过标准 / Pass**：各端口 `loc` 互不相同、符合预设国家，`chatgpt` 返回 200。
Ports yield distinct expected `loc`, all `chatgpt` 200.

---

## 5. 客户端订阅 / Client subscription

```bash
# 生成订阅后检查节点数与策略组
bash scripts/gen-sub.sh
grep -c '^  - name:' ./sub.yaml      # 节点数 = 基础线路 + relay
grep -E 'type: (select|url-test|fallback)' ./sub.yaml
```

**通过标准 / Pass**：节点数与预期一致；`手动选择`(select)、`自动选择`(url-test)、`GPT 专用`(fallback) 三组都非空。
Node count matches expectation; all three groups non-empty.

**分发端点一致性 / Distribution endpoint parity**：本地 `sub.yaml` 正确不等于线上订阅已更新。若订阅经 Worker / CDN 分发，要带密钥拉取**线上端点**，按"节点名 → server/端口"配对逐项核对，不能只数节点数或只看构建产物；同时确认健康检查公开可达、无密钥被拒。
A correct local `sub.yaml` does not mean the served subscription is updated. When a Worker/CDN distributes it, fetch the **live endpoint** with the key and compare each "name → server/port" mapping against the source — not just counts or build artifacts; also confirm the health route is public and keyless requests are rejected.

```bash
curl -s -o /dev/null -w '%{http_code}\n' "https://<HOST>/health"        # 200
curl -s -o /dev/null -w '%{http_code}\n' "https://<HOST>/<PATH>"          # 期望 403
curl -s "https://<HOST>/<PATH>?key=<KEY>" | grep -E 'name:|server:' | head
# 若返回 base64，先 base64 -d 再核对
```

客户端仍显示旧节点时，强制刷新 provider 或重新激活订阅（HTTP provider 有本地缓存，可能不随服务端即时更新）；偶发 `http=000` 多为本地代理瞬断，重试即可，不要误判为服务端故障。
If the client still shows old nodes, force-refresh the provider or re-activate the subscription (HTTP providers cache locally and may not update immediately). An intermittent `http=000` is usually a local proxy blip — retry before blaming the server.

---

## 6. 业务侧终验 / Final business check

客户端切到目标出口后，在本地浏览器或带代理的终端确认：
After switching to the target exit in the client:

```bash
# 出口 IP 与归属
curl -s https://ipinfo.io/json | python3 -m json.tool | grep -E '"ip"|"country"|"region"|"city"'

# 目标站点可访问
curl -s -o /dev/null -w 'target: %{http_code}\n' https://chatgpt.com/
```

**通过标准 / Pass**：出口 IP 归属与所选国家一致，目标站点 200 且不再返回地区封锁页。
Exit IP country matches the selected one; target returns 200, no region-block page.

---

## 常见失真来源 / Common sources of false results

- 本地客户端处于 TUN/全局模式时，本机 `curl --interface` 结果全部被劫持到 utun，**要到 VPS 侧测**。
- With TUN/global mode on, local `curl --interface` is hijacked into utun — test from the VPS side.
- 并发探测实例过多会 OOM，每批 ≤4，小机器串行。
- Too many concurrent probes OOM; batch ≤4, serialize on small machines.
- ProxyIP 会漂移，部署后定期重跑第 2 步复核。
- ProxyIPs drift; re-run step 2 periodically after deployment.
