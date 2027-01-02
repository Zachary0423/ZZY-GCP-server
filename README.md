# ZZY-GCP-server

基于 **GCP 台湾节点（`asia-east1`）** 搭建个人 **VLESS + REALITY（TCP 443）+ Hysteria2（UDP 8443）双协议共存** 代理服务，配合 **`vnstat` 流量统计（含可选的 `systemd timer` 月流量上限自动熔断，当前已停用）**，并结合 **GitHub Secret Gist** 实现 **FlClash** 全平台多设备订阅同步与自动回退的极简教程。

> ⚠️ **安全说明**：本仓库为公开文档，所有 IP、UUID、密钥与订阅地址均已使用占位符代替。请勿将你的真实订阅链接或密钥上传至公开仓库或第三方在线订阅转换站。

### 现有服务端运行组件一览

| 组件 / 服务 | 端口 / 触发方式 | 作用说明 |
| :--- | :--- | :--- |
| **`xray.service`** | `TCP 443` | Xray `v26.6.27` 核心，提供 VLESS + REALITY 代理（已关闭访问明细日志），校园网等封 UDP 环境下作为高兼容主/备线路 |
| **`hysteria-server.service`** | `UDP 8443` | Hysteria2 核心（ECDSA 自签证书指纹固定 + `www.asus.com` 伪装），利用 Brutal 拥塞控制应对晚高峰高丢包链路 |
| **`vnstat.service`** | 常驻守护进程 | 持续统计默认网卡出/入站流量，供月流量查询（及可选熔断判断）使用 |
| **`traffic-guard.timer`** / **`.service`** | **当前已停用**（可选每 5 分钟） | 保留在服务端，未启用；如需防超额扣费可重新开启（达 `480 GiB` 自动停止代理、跨月自动恢复） |
| **`/usr/local/bin/traffic`** | 手动命令 | 支持 `ssh zzy-gcp-server traffic` 一键查看本月出/入站流量（无限制）、Xray / Hysteria2 与熔断守护状态 |
| **`sshd` + BBR (`fq`)** | `TCP 22` | 仅允许 SSH 公钥认证管理服务器；内核开启 BBR、`tcp_mtu_probing` 与 16 MiB 收发缓冲 |

---

## 一、 成本与 GCP 建机避坑

以 **Google AI Ultra 5x**（每月含 40 美元 GCP 赠金，可累计滚动）为例：

| 项目 | 推荐配置 | 预估月费 | 备注 |
| :--- | :--- | :--- | :--- |
| **区域 / 机型** | `asia-east1`（台湾）/ `e2-micro`（标准预配） | ~7.08 美元 | 个人使用完全足够 |
| **系统磁盘** | Debian 12/13，**30 GB 标准永久性磁盘** | **0.00 美元** | 吃满全球 30 GB 标准盘免费额度 |
| **公网 IP** | 1 个静态外部 IPv4 | ~3.65 美元 | 与临时 IP 同价，但重启不换地址 |
| **网络层级** | **标准层级 (Standard Tier)** | **前 200 GiB 免费** | 超出 0.085 美元/GiB，入站永久免费 |
| **月度预算** | 固定成本约 **10.7 美元/月** | 赠金剩余 ~29.3 美元 | **总计约 540 GiB/月出站全由赠金覆盖** |

### 建机必查 4 项（防止产生隐藏费用）
1. **先设预算告警**：`Billing → Budgets & alerts` 新建月预算；展开「其他节省」**只勾选「免费层级」、不勾选「促销/赠金」**，金额设 **35 美元**（赠金耗尽前提前邮件预警）。
2. **网络设置（最关键）**：
   * 勾选 **允许 HTTP 流量**、**允许 HTTPS 流量**（放行 TCP `80` / `443`），并在 **VPC 网络 → 防火墙** 中额外放行入站 **UDP `8443`**（供 Hysteria2 使用）；
   * 展开网络接口 `nic0` → 网络服务层级改为 **标准 (Standard)**（默认的 Premium Tier 无 200 GiB 免费额度且大陆方向流量贵近 3 倍）；
   * 外部 IPv4 改为 **预留静态外部 IPv4 地址**。
3. **关闭自动备份**：左侧「数据保护」→ 选 **无备份**（避开快照存储费）。
4. **关闭监控代理**：左侧「可观测性」→ 取消勾选 **安装 Ops Agent**（省内存，避免额外日志监控费）。

---

## 二、 本地 SSH 免密快捷登录配置

1. **生成本机 SSH 密钥**（如已有可跳过）：
   ```bash
   ssh-keygen -t ed25519 -C "<YOUR_USER>" -f ~/.ssh/id_ed25519
   ```
2. **将公钥写入服务器**（在 GCP 网页版 SSH 终端运行，不额外创建多余用户；支持多台设备各自用 `>>` 追加）：
   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh && echo "<你的 id_ed25519.pub 公钥内容>" >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
   ```
   > **提示**：如果是通过 **GCP 网页控制台（编辑 VM / 元数据 → SSH 密钥）** 粘贴公钥，需把公钥末尾注释改为 `<YOUR_USER>`，否则 GCP 会按末尾注释新建同名 Linux 用户。
3. **在本机 `~/.ssh/config` 中配置别名**（避免每次输入 IP 和用户名，且切勿上传到公开仓库）：
   ```sshconfig
   Host zzy-gcp-server
       HostName <YOUR_SERVER_IP>
       User <YOUR_USER>
       IdentityFile ~/.ssh/id_ed25519
       IdentitiesOnly yes
       ServerAliveInterval 60
       ServerAliveCountMax 3
   ```
4. 配置完成后，在任意终端直接运行即可免密登录：
   ```bash
   ssh zzy-gcp-server
   ```

---

## 三、 服务端部署（BBR + Xray VLESS REALITY + Hysteria2）

SSH 登录台湾服务器后，按顺序执行以下步骤。

### 1. 开启 BBR 拥塞控制与收发缓冲区调优

同时调大 UDP / TCP 内核缓冲区（16 MiB）并开启 `tcp_mtu_probing`，兼顾 Xray 与 Hysteria2 在高丢包跨境链路下的吞吐：

```bash
cat <<EOF | sudo tee /etc/sysctl.d/99-bbr.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 131072 16777216
net.ipv4.tcp_wmem = 4096 16384 16777216
net.ipv4.tcp_mtu_probing = 1
EOF
sudo sysctl --system
/usr/sbin/sysctl net.ipv4.tcp_congestion_control net.core.rmem_max net.core.wmem_max
```

### 2. 安装 Xray 核心（推荐指定 `v26.6.27`）

> **版本说明**：Xray `v26.7.11+` 起默认开启 `minClientVer` 限制，`v26.9.8+` 起强制校验 `X25519MLKEM768`，容易导致部分客户端（如 FlClash PRE 的 Rust Concord 核心、旧版 Mihomo 等）报 `REALITY authentication failed`。服务端安装 **`v26.6.27`** 兼容性最稳。

```bash
sudo apt-get update && sudo apt-get install -y curl openssl ca-certificates
curl -fsSL https://github.com/XTLS/Xray-install/raw/main/install-release.sh | sudo bash -s -- install --version 26.6.27
```

### 3. 生成密钥与参数

```bash
xray uuid              # -> <UUID>
xray x25519            # -> <PRIVATE_KEY> 和 <PUBLIC_KEY>（新版中名为 Password）
openssl rand -hex 8    # -> <SHORT_ID>
```

### 4. 写入配置 `/usr/local/etc/xray/config.json`

伪装目标（`target` / `serverNames`）建议选择**台湾周边低延迟、支持 TLS 1.3 + HTTP/2、国内可直连且非烂大街**的正规域名（如 `www.asus.com`），同时设置 `"access": "none"` 关闭每次连接的访问日志，降低 `journald` 内存与磁盘写入开销：

```json
{
  "log": {
    "loglevel": "warning",
    "access": "none"
  },
  "inbounds": [
    {
      "listen": "0.0.0.0",
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "<UUID>",
            "flow": "xtls-rprx-vision"
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "target": "www.asus.com:443",
          "xver": 0,
          "serverNames": [
            "www.asus.com"
          ],
          "privateKey": "<PRIVATE_KEY>",
          "shortIds": [
            "<SHORT_ID>"
          ],
          "minClientVer": "0.0.0"
        }
      },
      "sniffing": {
        "enabled": true,
        "destOverride": ["http", "tls", "quic"],
        "routeOnly": true
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "tag": "direct"
    },
    {
      "protocol": "blackhole",
      "tag": "block"
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      {
        "type": "field",
        "ip": ["geoip:private"],
        "outboundTag": "block"
      }
    ]
  }
}
```

### 5. 验证并启动

```bash
sudo -u xray /usr/local/bin/xray run -test -config /usr/local/etc/xray/config.json
sudo systemctl enable --now xray
sudo systemctl is-active xray
```

在本地电脑测试伪装回落是否正常（返回 `HTTP/1.1 200 OK` 或 `HTTP/2 200` 即正常）：

```bash
curl -sI --resolve www.asus.com:443:<YOUR_SERVER_IP> https://www.asus.com/ | head -n 3
```

### 6. 加装 Hysteria2（UDP `8443`，应对晚高峰高丢包）

与 Xray（`TCP 443`）零端口冲突，无需域名（使用纯 IP / SNI 自签 ECDSA 证书 + SHA-256 指纹固定，并配置 `www.asus.com` 反向伪装）。GCP 需在 VPC 防火墙放行入站 `UDP 8443`：

```bash
# 1) 安装官方 Hysteria2（自动创建 hysteria 用户与 systemd 服务）
curl -fsSL https://get.hy2.sh/ | sudo bash

# 2) 生成自签 ECDSA P-256 证书并提取 64 位 SHA-256 指纹（<HY2_CERT_SHA256>）
sudo mkdir -p /etc/hysteria
sudo openssl ecparam -name prime256v1 -genkey -noout -out /etc/hysteria/server.key
sudo openssl req -new -x509 -key /etc/hysteria/server.key \
  -out /etc/hysteria/server.crt \
  -subj "/CN=www.asus.com" \
  -addext "subjectAltName=DNS:www.asus.com,IP:<YOUR_SERVER_IP>" \
  -days 3650
sudo openssl x509 -in /etc/hysteria/server.crt -noout -fingerprint -sha256 | sed 's/.*=//; s/://g' | tr 'A-Z' 'a-z'

# 3) 生成随机高强度连接密码（<HY2_PASSWORD>）并写入 /etc/hysteria/config.yaml
openssl rand -base64 24 | tr -d '+/=' | head -c 28
cat <<'EOF' | sudo tee /etc/hysteria/config.yaml > /dev/null
listen: :8443

tls:
  cert: /etc/hysteria/server.crt
  key: /etc/hysteria/server.key

auth:
  type: password
  password: <HY2_PASSWORD>

masquerade:
  type: proxy
  proxy:
    url: https://www.asus.com
    rewriteHost: true
EOF

sudo chown -R hysteria:hysteria /etc/hysteria
sudo chmod 600 /etc/hysteria/server.key /etc/hysteria/config.yaml
sudo chmod 644 /etc/hysteria/server.crt

# 4) 启动并验证
sudo systemctl enable --now hysteria-server
sudo systemctl is-active hysteria-server
sudo ss -ulnp | grep 8443
```

---

## 四、 FlClash 配置与多设备同步（Secret Gist）

### 1. FlClash 完整分流配置模板（`gcp-tw.yaml`）

替换 `<YOUR_SERVER_IP>`、`<UUID>`、`<PUBLIC_KEY>`、`<SHORT_ID>`、`<HY2_PASSWORD>`、`<HY2_CERT_SHA256>` 后即可使用。通过 **`自动选择`（`fallback`）策略组**，在允许 UDP 的网络优先走 `GCP-TW-Hysteria2` 抗高丢包，在屏蔽 UDP 的校园网自动回退到 `GCP-TW-Reality (TCP 443)`，同时保留 `节点选择` 中的 `DIRECT`（适合港澳/直连外网场景随时切直连，且 `AI 服务` 仍独立走台湾 GCP）；内置 MetaCubeX 官方 `mrs` 规则集，实现**国内直连 / 海外及 AI 走台湾 / Tailscale 内网直连**：

```yaml
mixed-port: 7890
allow-lan: false
bind-address: "*"
mode: rule
log-level: warning
ipv6: false
unified-delay: true
tcp-concurrent: true
find-process-mode: strict
global-client-fingerprint: chrome

profile:
  store-selected: true
  store-fake-ip: true

sniffer:
  enable: true
  parse-pure-ip: true
  sniff:
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    TLS:
      ports: [443, 8443]
    QUIC:
      ports: [443, 8443]
  skip-domain:
    - "Mijia Cloud"
    - "+.push.apple.com"

dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "+.lan"
    - "+.local"
    - "+.ts.net"
    - "localhost.ptlogin2.qq.com"
    - "+.msftconnecttest.com"
    - "+.msftncsi.com"
    - "time.*.com"
    - "ntp.*.com"
    - "+.market.xiaomi.com"
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query
  proxy-server-nameserver:
    - 223.5.5.5
    - 119.29.29.29

proxies:
  - name: "GCP-TW-Reality"
    type: vless
    server: <YOUR_SERVER_IP>
    port: 443
    uuid: <UUID>
    network: tcp
    udp: true
    tls: true
    flow: xtls-rprx-vision
    servername: www.asus.com
    client-fingerprint: chrome
    reality-opts:
      public-key: <PUBLIC_KEY>
      short-id: <SHORT_ID>

  - name: "GCP-TW-Hysteria2"
    type: hysteria2
    server: <YOUR_SERVER_IP>
    port: 8443
    password: <HY2_PASSWORD>
    sni: www.asus.com
    fingerprint: <HY2_CERT_SHA256>
    skip-cert-verify: true
    up: "30 Mbps"
    down: "100 Mbps"

proxy-groups:
  - name: "节点选择"
    type: select
    proxies:
      - "自动选择"
      - "GCP-TW-Hysteria2"
      - "GCP-TW-Reality"
      - DIRECT

  - name: "自动选择"
    type: fallback
    url: http://cp.cloudflare.com/generate_204
    interval: 120
    proxies:
      - "GCP-TW-Hysteria2"
      - "GCP-TW-Reality"

  - name: "AI 服务"
    type: select
    proxies:
      - "自动选择"
      - DIRECT

  - name: "漏网之鱼"
    type: select
    proxies:
      - "节点选择"
      - DIRECT

rule-providers:
  private-domain:
    type: http
    behavior: domain
    format: mrs
    proxy: DIRECT
    url: "https://testingcf.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/geo/geosite/private.mrs"
    path: ./ruleset/private-domain.mrs
    interval: 86400

  private-ip:
    type: http
    behavior: ipcidr
    format: mrs
    proxy: DIRECT
    url: "https://testingcf.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/geo/geoip/private.mrs"
    path: ./ruleset/private-ip.mrs
    interval: 86400

  ai-domain:
    type: http
    behavior: domain
    format: mrs
    proxy: DIRECT
    url: "https://testingcf.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/geo/geosite/category-ai-!cn.mrs"
    path: ./ruleset/ai-domain.mrs
    interval: 86400

  gfw-domain:
    type: http
    behavior: domain
    format: mrs
    proxy: DIRECT
    url: "https://testingcf.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/geo/geosite/gfw.mrs"
    path: ./ruleset/gfw-domain.mrs
    interval: 86400

  geolocation-not-cn:
    type: http
    behavior: domain
    format: mrs
    proxy: DIRECT
    url: "https://testingcf.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/geo/geosite/geolocation-!cn.mrs"
    path: ./ruleset/geolocation-not-cn.mrs
    interval: 86400

  cn-domain:
    type: http
    behavior: domain
    format: mrs
    proxy: DIRECT
    url: "https://testingcf.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/geo/geosite/cn.mrs"
    path: ./ruleset/cn-domain.mrs
    interval: 86400

  cn-ip:
    type: http
    behavior: ipcidr
    format: mrs
    proxy: DIRECT
    url: "https://testingcf.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@meta/geo/geoip/cn.mrs"
    path: ./ruleset/cn-ip.mrs
    interval: 86400

rules:
  # 服务器本身、局域网与 Tailscale 内网虚拟段直连
  - IP-CIDR,<YOUR_SERVER_IP>/32,DIRECT,no-resolve
  - IP-CIDR,100.64.0.0/10,DIRECT,no-resolve
  - DOMAIN-SUFFIX,ts.net,DIRECT
  - RULE-SET,private-domain,DIRECT
  - RULE-SET,private-ip,DIRECT,no-resolve

  # Tailscale 登录与控制面走代理
  - DOMAIN-SUFFIX,tailscale.com,节点选择
  - DOMAIN-SUFFIX,tailscale.io,节点选择

  # AI 工具走独立分组
  - RULE-SET,ai-domain,AI 服务

  # 海外及受限域名走代理（DNS 解析前命中，避免污染）
  - RULE-SET,gfw-domain,节点选择
  - RULE-SET,geolocation-not-cn,节点选择

  # 国内直连
  - RULE-SET,cn-domain,DIRECT
  - RULE-SET,cn-ip,DIRECT

  # 兜底策略
  - MATCH,漏网之鱼
```

### 2. 用 GitHub Secret Gist 做永久订阅（改一次，全端同步）

相比公开仓库（会泄露密钥）和私有仓库（Raw 链接 token 约 7 天过期），**Secret Gist** 搜不到且 Raw 链接永久有效：

1. 安装并登录 GitHub CLI：
   ```bash
   gh auth login -h github.com -p https -w -s gist
   ```
2. 创建私密 Gist（不要加 `--public`）：
   ```bash
   gh gist create gcp-tw.yaml -d "FlClash Private Subscription"
   ```
3. 获取永久订阅链接：打开 Gist 页面点击 **Raw**，**删掉 URL 中间那串 40 位 commit 版本号**，整理成如下格式：
   ```text
   https://gist.githubusercontent.com/<YOUR_GITHUB_USER>/<GIST_ID>/raw/gcp-tw.yaml
   ```
4. 在电脑、手机等所有设备的 **FlClash → 配置 → 添加 URL** 中填入该链接即可。

---

## 五、 流量监控与可选月流量熔断

> **当前状态**：由于 GCP 新手赠金充足，服务端已**取消月流量限制**（`traffic-guard.timer` 已执行 `disable --now` 停用，不再自动停止代理服务），仅保留 `vnstat` 统计与 `traffic` 查询命令。下方脚本与 systemd unit 仍保留在服务器上，后续赠金快用完时可随时重新启用。

GCP 按 **UTC 自然月**（北京时间每月 1 号 08:00）统计网卡**总出站流量（TX）**。以下为 `vnstat` 安装与可选的 `480 GiB` 熔断守护配置（保留 SSH 管理）：

### 1. 安装依赖

```bash
sudo apt-get update && sudo apt-get install -y vnstat jq
sudo systemctl enable --now vnstat
```

### 2. 创建熔断脚本 `/usr/local/sbin/traffic-guard.sh`

```bash
cat <<'EOF' | sudo tee /usr/local/sbin/traffic-guard.sh > /dev/null
#!/usr/bin/env bash
set -euo pipefail

LIMIT_GIB=480
LIMIT_BYTES=$((LIMIT_GIB * 1024 * 1024 * 1024))
STATE_FILE="/var/lib/traffic-guard.tripped"
SERVICES=("xray" "hysteria-server")

IFACE=$(ip -o -4 route show to default | awk '{print $5}' | head -n 1)
YEAR=$(date -u +%Y)
MONTH=$(date -u +%-m)
YM=$(date -u +%Y-%m)

TX_BYTES=$(vnstat -i "$IFACE" --json m 2>/dev/null | jq -r --argjson y "$YEAR" --argjson m "$MONTH" '
  (.interfaces[0].traffic.month // [] | map(select(.date.year == $y and .date.month == $m)) | .[0].tx) // 0
')
TX_GIB=$(awk -v b="$TX_BYTES" 'BEGIN { printf "%.2f", b / 1073741824 }')

if (( TX_BYTES >= LIMIT_BYTES )); then
  echo "$YM" > "$STATE_FILE"
  for svc in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$svc"; then
      systemctl stop "$svc"
      logger -t traffic-guard "LIMIT REACHED (${TX_GIB} GiB >= ${LIMIT_GIB} GiB on ${IFACE} for ${YM}): stopped ${svc}"
      echo "TRIPPED: stopped ${svc} (${TX_GIB}/${LIMIT_GIB} GiB)"
    fi
  done
else
  # 若上个月曾触发过熔断，跨入新 UTC 月份后自动恢复服务
  if [[ -f "$STATE_FILE" ]]; then
    TRIPPED_YM=$(cat "$STATE_FILE" 2>/dev/null || true)
    if [[ "$TRIPPED_YM" != "$YM" ]]; then
      rm -f "$STATE_FILE"
      for svc in "${SERVICES[@]}"; do
        if systemctl is-enabled --quiet "$svc" 2>/dev/null && ! systemctl is-active --quiet "$svc"; then
          systemctl start "$svc"
          logger -t traffic-guard "NEW MONTH (${YM}): auto-restarted ${svc} after ${TRIPPED_YM} cap"
          echo "RESTORED: started ${svc} for new month ${YM}"
        fi
      done
    fi
  fi
  echo "OK: ${YM} TX ${TX_GIB} / ${LIMIT_GIB} GiB on ${IFACE}"
fi
EOF
sudo chmod 755 /usr/local/sbin/traffic-guard.sh
```

### 3. 配置定时任务（每 5 分钟检查）

```bash
# systemd service & timer
cat <<'EOF' | sudo tee /etc/systemd/system/traffic-guard.service > /dev/null
[Unit]
Description=Monthly Outbound Traffic Cap Guard (480 GiB)
After=network.target vnstat.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/traffic-guard.sh
EOF

cat <<'EOF' | sudo tee /etc/systemd/system/traffic-guard.timer > /dev/null
[Unit]
Description=Run Monthly Outbound Traffic Cap Guard every 5 minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=5min
Unit=traffic-guard.service

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
# 如需开启 480 GiB 熔断守护：
# sudo systemctl enable --now traffic-guard.timer
# 当前保持停用（取消流量限制）：
sudo systemctl disable --now traffic-guard.timer
sudo rm -f /var/lib/traffic-guard.tripped
```

### 4. 创建一键流量查询命令 `/usr/local/bin/traffic`

```bash
cat <<'EOF' | sudo tee /usr/local/bin/traffic > /dev/null
#!/usr/bin/env bash
set -euo pipefail

IFACE=$(ip -o -4 route show to default | awk '{print $5}' | head -n 1)
YEAR=$(date -u +%Y)
MONTH=$(date -u +%-m)
YM=$(date -u +%Y-%m)

TX_BYTES=$(vnstat -i "$IFACE" --json m 2>/dev/null | jq -r --argjson y "$YEAR" --argjson m "$MONTH" '
  (.interfaces[0].traffic.month // [] | map(select(.date.year == $y and .date.month == $m)) | .[0].tx) // 0
')
RX_BYTES=$(vnstat -i "$IFACE" --json m 2>/dev/null | jq -r --argjson y "$YEAR" --argjson m "$MONTH" '
  (.interfaces[0].traffic.month // [] | map(select(.date.year == $y and .date.month == $m)) | .[0].rx) // 0
')
TX_GIB=$(awk -v b="$TX_BYTES" 'BEGIN { printf "%.2f", b / 1073741824 }')
RX_GIB=$(awk -v b="$RX_BYTES" 'BEGIN { printf "%.2f", b / 1073741824 }')

GUARD_ENABLED=$(systemctl is-enabled traffic-guard.timer 2>/dev/null || true)
GUARD_ACTIVE=$(systemctl is-active traffic-guard.timer 2>/dev/null || true)
XRAY_STATE=$(systemctl is-active xray 2>/dev/null || true)
HY2_STATE=$(systemctl is-active hysteria-server 2>/dev/null || true)

echo "=== GCP 台湾服务器月流量统计 (${YM} UTC, 网卡 ${IFACE}) ==="
echo "出站 (计费 TX): ${TX_GIB} GiB (无限制)"
echo "入站 (免费 RX): ${RX_GIB} GiB"
echo "Xray 状态:      ${XRAY_STATE:-inactive}"
echo "Hysteria2 状态: ${HY2_STATE:-inactive}"
echo "流量熔断守护:   ${GUARD_ENABLED:-disabled} / ${GUARD_ACTIVE:-inactive}"
EOF
sudo chmod 755 /usr/local/bin/traffic
```

配置完成后，在本地终端执行 `ssh zzy-gcp-server traffic` 即可一键查看本月出/入站流量、Xray / Hysteria2 状态与熔断守护开关状态。

---

## 六、 FlClash 内置 Tailscale 与无 TUN 进阶用法

新版 **FlClash** 已内置 Tailscale 客户端并支持 **前置代理** 与 **入站端口转发**，单软件即可替代「官方 Tailscale + 代理客户端」，避免多 TUN 网卡冲突：

1. **绕过校园网屏蔽 Tailscale 域名**：
   - 在 FlClash **工具 → Tailscale 设置** 中开启 **前置代理**（选择可用代理分组），Tailscale 控制面即可稳定上线。
   - **本机作为被控端（入站）**：在 **入站端口** 中按需放行本机服务端口（如 Windows SSH `TCP 22`、远程桌面 RDP `TCP 3389` + `UDP 3389`），**无需开启系统代理或 TUN 虚拟网卡**，外部 Tailscale 设备即可直接连入。
2. **外网/校园网开 TUN 连不上 Google 的 DNS 避坑**：
   - 部分机场订阅在 `nameserver-policy` 中将 `+.google.com` 等域名强制绑定到 `https://8.8.8.8/dns-query` 且开启 `respect-rules: true`。当代理组切为 `DIRECT` 且校园防火墙拦截直连 `8.8.8.8:443` 时，会导致开 TUN 后 DNS 解析失败。
   - 解决：在 FlClash **工具 → DNS** 开启 **覆写 DNS**，清空 `nameserver-policy` 与 `fallback`，将 `nameserver` 设为 `system`（或校园网可直连的 `https://223.5.5.5/dns-query`）。
3. **不开 TUN / 不开系统代理，直接 SSH 免密访问其他 Tailscale 设备**：
   - 只要 FlClash 在运行，其本地混合端口 `127.0.0.1:7890` 即支持转发至内置 Tailscale 网络。在 Windows 本机 `~/.ssh/config` 中配置别名与代理（利用 Git 自带的 `connect.exe`）：
     ```sshconfig
     # 示例：为 Tailscale 内的 Windows / Linux 设备配置别名
     Host <REMOTE_HOST_ALIAS>
         HostName <TAILSCALE_IP>
         User <REMOTE_USER>
         IdentityFile ~/.ssh/id_ed25519
         ServerAliveInterval 60
         ServerAliveCountMax 3

     # Tailscale 内网设备（无需开 TUN/系统代理，自动经 FlClash 7890 转发）
     # 注意：OpenSSH 的 Host 规则只匹配命令行输入的别名，不匹配改写后的 HostName，
     # 因此自定义别名必须与 100.* *.ts.net 一并列出（或单独写入 ProxyCommand）。
     Host <REMOTE_HOST_ALIAS> 100.* *.ts.net
         ProxyCommand C:/PROGRA~1/Git/ucrt64/bin/connect.exe -S 127.0.0.1:7890 %h %p
         ServerAliveInterval 60
         ServerAliveCountMax 3
         StrictHostKeyChecking accept-new
     ```
   - **Windows 被控端开启 OpenSSH 免密登录（避开管理员路径与 UTF-8 BOM 两个经典坑）**：
     - 当被控端 Windows 账户属于本地 `Administrators` 组时，OpenSSH 默认校验 `C:\ProgramData\ssh\administrators_authorized_keys`（而非用户目录下的 `authorized_keys`），且该文件 ACL 必须禁用继承并仅授权 `SYSTEM` 与 `Administrators`；
     - Windows PowerShell 5.1 写入公钥必须加 `-Encoding ascii`，避免写入 UTF-8 BOM 导致密钥认证失败。
     - 在被控端以 **管理员身份打开 PowerShell** 执行一次（确保 `sshd` 服务已启动、防火墙放行 `TCP 22`，且 FlClash Tailscale 入站放行 `TCP 22`）：
       ```powershell
       $pub = "<控制端的 id_ed25519.pub 公钥内容>"
       # 1) 写入管理员专用路径并用通用 SID 设严格权限（纯 ASCII 防 BOM）
       $adminFile = "C:\ProgramData\ssh\administrators_authorized_keys"
       Add-Content -Path $adminFile -Value $pub -Encoding ascii
       icacls $adminFile /inheritance:r /grant "*S-1-5-32-544:F" /grant "*S-1-5-18:F"
       # 2) 同时写入当前用户目录备用
       New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh" | Out-Null
       Add-Content -Path "$env:USERPROFILE\.ssh\authorized_keys" -Value $pub -Encoding ascii
       ```
   - 配置完成后，即使**关闭系统代理与 TUN**，在终端直接 `ssh <REMOTE_HOST_ALIAS>` 或 `ssh <REMOTE_USER>@<TAILSCALE_IP>` 即可免密登录。

4. **不开 TUN 通过 SSH 隧道 + 1Remote 一键连接 Windows 远程桌面（RDP）**：
   - **核心避坑（为什么不能填 `127.0.0.1`）**：
     - Windows 远程桌面客户端（`mstsc` 及 1Remote 底层 RDP 控件）不支持原生 SOCKS5 代理，且对 `127.0.0.1` 做了本地回环硬拦截——即使端口映射为 `127.0.0.1:13389`，也会直接报错：**「计算机无法连接到远程计算机上的另一个控制台会话，原因是你正在运行一个控制台会话」**。
     - **解法**：将本地隧道绑定地址改为 **`127.0.0.2`**（同属 `127.0.0.0/8` 回环段，但不会触发 Windows RDP 的 `127.0.0.1` 回环检测）：
       ```powershell
       ssh -N -L 127.0.0.2:13389:127.0.0.1:3389 <REMOTE_HOST_ALIAS>
       ```
       随后在 `mstsc` 或 1Remote 中连接 **`127.0.0.2:13389`** 即可直达远端桌面。
   - **1Remote 一键自动启停隧道脚本（无需手动开终端）**：
     1. 在控制端 `%USERPROFILE%\.ssh\scripts\` 目录下创建 `rdp-tunnel-start.ps1`（使用纯 .NET 端口检测，首次建连约 1 秒、复用约 0.3 秒，后台静默运行）：
        ```powershell
        param(
            [Parameter(Mandatory = $true)]
            [string]$HostAlias,
            [string]$LocalAddress = '127.0.0.2',
            [int]$LocalPort = 13389,
            [int]$RemotePort = 3389,
            [int]$TimeoutSec = 15
        )

        $ErrorActionPreference = 'Stop'
        $pidFile = Join-Path $env:TEMP ("1remote-rdp-tunnel-{0}-{1}.pid" -f $HostAlias, $LocalPort)

        function Test-LocalPortListening([string]$Addr, [int]$Port) {
            $listeners = [System.Net.NetworkInformation.IPGlobalProperties]::GetIPGlobalProperties().GetActiveTcpListeners()
            foreach ($ep in $listeners) {
                if ($ep.Port -eq $Port) {
                    $a = $ep.Address.ToString()
                    if ($a -eq $Addr -or $a -eq '0.0.0.0' -or $a -eq '::') { return $true }
                }
            }
            return $false
        }

        if (Test-Path -LiteralPath $pidFile) {
            $oldPidRaw = (Get-Content -LiteralPath $pidFile -ErrorAction SilentlyContinue | Select-Object -First 1)
            $oldPid = 0
            if ([int]::TryParse($oldPidRaw, [ref]$oldPid)) {
                $oldProc = Get-Process -Id $oldPid -ErrorAction SilentlyContinue
                if ($oldProc -and $oldProc.ProcessName -eq 'ssh' -and (Test-LocalPortListening -Addr $LocalAddress -Port $LocalPort)) {
                    exit 0
                }
                if ($oldProc -and $oldProc.ProcessName -eq 'ssh') {
                    Stop-Process -Id $oldPid -Force -ErrorAction SilentlyContinue
                }
            }
            Remove-Item -LiteralPath $pidFile -Force -ErrorAction SilentlyContinue
        }

        if (Test-LocalPortListening -Addr $LocalAddress -Port $LocalPort) {
            $existing = Get-NetTCPConnection -LocalAddress $LocalAddress -LocalPort $LocalPort -State Listen -ErrorAction SilentlyContinue | Select-Object -First 1
            if ($existing) {
                $ep = Get-Process -Id $existing.OwningProcess -ErrorAction SilentlyContinue
                if ($ep -and $ep.ProcessName -eq 'ssh') {
                    $ep.Id | Set-Content -LiteralPath $pidFile -Encoding ascii
                    exit 0
                }
                Write-Error "Local endpoint ${LocalAddress}:${LocalPort} is already in use."
                exit 2
            }
        }

        $sshExe = (Get-Command ssh.exe -ErrorAction Stop).Source
        $sshArgs = @(
            '-N', '-o', 'BatchMode=yes', '-o', 'ExitOnForwardFailure=yes',
            '-o', 'ServerAliveInterval=30', '-o', 'ServerAliveCountMax=3', '-o', 'ConnectTimeout=10',
            '-L', ("{0}:{1}:127.0.0.1:{2}" -f $LocalAddress, $LocalPort, $RemotePort),
            $HostAlias
        )
        $proc = Start-Process -FilePath $sshExe -ArgumentList $sshArgs -WindowStyle Hidden -PassThru
        $proc.Id | Set-Content -LiteralPath $pidFile -Encoding ascii

        $deadline = (Get-Date).AddSeconds($TimeoutSec)
        while ((Get-Date) -lt $deadline) {
            if ($proc.HasExited) {
                Remove-Item -LiteralPath $pidFile -Force -ErrorAction SilentlyContinue
                Write-Error "SSH tunnel to $HostAlias exited early with code $($proc.ExitCode)."
                exit 1
            }
            if (Test-LocalPortListening -Addr $LocalAddress -Port $LocalPort) { exit 0 }
            Start-Sleep -Milliseconds 100
        }

        if (-not $proc.HasExited) { Stop-Process -Id $proc.Id -Force -ErrorAction SilentlyContinue }
        Remove-Item -LiteralPath $pidFile -Force -ErrorAction SilentlyContinue
        Write-Error "Timed out waiting for SSH tunnel on ${LocalAddress}:${LocalPort}."
        exit 1
        ```
     2. 同目录创建 `rdp-tunnel-stop.ps1`（断开会话时自动回收隧道进程）：
        ```powershell
        param(
            [Parameter(Mandatory = $true)]
            [string]$HostAlias,
            [string]$LocalAddress = '127.0.0.2',
            [int]$LocalPort = 13389
        )

        $ErrorActionPreference = 'SilentlyContinue'
        $pidFile = Join-Path $env:TEMP ("1remote-rdp-tunnel-{0}-{1}.pid" -f $HostAlias, $LocalPort)

        function Test-LocalPortListening([int]$Port) {
            $listeners = [System.Net.NetworkInformation.IPGlobalProperties]::GetIPGlobalProperties().GetActiveTcpListeners()
            foreach ($ep in $listeners) { if ($ep.Port -eq $Port) { return $true } }
            return $false
        }

        if (Test-Path -LiteralPath $pidFile) {
            $pidRaw = (Get-Content -LiteralPath $pidFile | Select-Object -First 1)
            $targetPid = 0
            if ([int]::TryParse($pidRaw, [ref]$targetPid)) {
                $p = Get-Process -Id $targetPid
                if ($p -and $p.ProcessName -eq 'ssh') { Stop-Process -Id $targetPid -Force }
            }
            Remove-Item -LiteralPath $pidFile -Force
        }

        if (Test-LocalPortListening -Port $LocalPort) {
            Start-Sleep -Milliseconds 150
            if (Test-LocalPortListening -Port $LocalPort) {
                $conns = Get-NetTCPConnection -LocalPort $LocalPort -State Listen
                foreach ($c in $conns) {
                    if ($c.LocalAddress -in @($LocalAddress, '127.0.0.1')) {
                        $p = Get-Process -Id $c.OwningProcess
                        if ($p -and $p.ProcessName -eq 'ssh') { Stop-Process -Id $c.OwningProcess -Force }
                    }
                }
            }
        }
        exit 0
        ```
     3. 同目录创建两个 `.cmd` 入口供 1Remote 直接调用（将 `<REMOTE_HOST_ALIAS>` 替换为 `~/.ssh/config` 中的实际别名；多台设备可分别分配不同本地端口如 `13389` / `13390`）：
        - `rdp-<alias>-start.cmd`：
          ```bat
          @echo off
          powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File "%~dp0rdp-tunnel-start.ps1" -HostAlias <REMOTE_HOST_ALIAS> -LocalPort 13389
          exit /b %ERRORLEVEL%
          ```
        - `rdp-<alias>-stop.cmd`：
          ```bat
          @echo off
          powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File "%~dp0rdp-tunnel-stop.ps1" -HostAlias <REMOTE_HOST_ALIAS> -LocalPort 13389
          exit /b %ERRORLEVEL%
          ```
     4. **1Remote RDP 会话配置要点**：
        - **地址**：`127.0.0.2`，**端口**：`13389`
        - **会话连接前运行脚本**：填入 `rdp-<alias>-start.cmd` 完整路径（可勾选「隐藏脚本运行窗口」）
        - **会话关闭后运行脚本**（可选）：填入 `rdp-<alias>-stop.cmd` 完整路径
        - **⚠️ 关键避坑**：务必**取消勾选「地址可用性检测 → 连接前检测地址是否可用」**！否则 1Remote 会在前置脚本运行之前先检测 `127.0.0.2:13389`，隧道尚未建立导致直接报错拦截、前置脚本根本不会被执行。
        - **账号登录提示**：Windows 开启 NLA 时，微软账号需填写账户密码（非本机 PIN），必要时用户名写成 `MicrosoftAccount\<你的邮箱>`；被控端需已开启系统远程桌面（`TermService` 监听 `3389`）。

---

## 七、 常用维护命令

```bash
# 本地一键查看本月出站流量、Xray / Hysteria2 与熔断守护状态
ssh zzy-gcp-server traffic

# 停用 / 重新启用 480 GiB 月流量熔断守护（服务端）
sudo systemctl disable --now traffic-guard.timer
sudo systemctl enable --now traffic-guard.timer

# 查看 Xray / Hysteria2 / vnstat / 熔断定时器运行状态与日志（服务端）
sudo systemctl status xray hysteria-server vnstat traffic-guard.timer
sudo journalctl -u xray -n 50 --no-pager
sudo journalctl -u hysteria-server -n 50 --no-pager

# 查看流量熔断检查日志（服务端）
sudo journalctl -u traffic-guard.service -n 20 --no-pager

# 查看逐日 / 逐月网卡流量明细（服务端）
vnstat -d 7
vnstat -m

# 更新云端 Secret Gist 订阅（本地改完 gcp-tw.yaml 后执行，各端 FlClash 点刷新即同步）
gh gist edit <GIST_ID> gcp-tw.yaml
```
