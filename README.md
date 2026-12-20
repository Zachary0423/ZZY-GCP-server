# ZZY-GCP-server

基于 **GCP 台湾节点（`asia-east1`）** 搭建个人 **VLESS + REALITY** 代理服务，并结合 **GitHub Secret Gist** 实现 **FlClash** 全平台多设备订阅同步的极简教程。

> ⚠️ **安全说明**：本仓库为公开文档，所有 IP、UUID、密钥与订阅地址均已使用占位符代替。请勿将你的真实订阅链接或密钥上传至公开仓库或第三方在线订阅转换站。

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
   * 勾选 **允许 HTTP 流量**、**允许 HTTPS 流量**（放行 `80` / `443`）；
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
2. **将公钥写入服务器**（在 GCP 网页版 SSH 终端运行，不额外创建多余用户）：
   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh && echo "<你的 id_ed25519.pub 公钥内容>" >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
   ```
3. **在本机 `~/.ssh/config` 中配置别名**（避免每次输入 IP 和用户名，且切勿上传到公开仓库）：
   ```sshconfig
   Host zzysgcpserver
       HostName <YOUR_SERVER_IP>
       User <YOUR_USER>
       IdentityFile ~/.ssh/id_ed25519
       ServerAliveInterval 60
       ServerAliveCountMax 3
   ```
4. 配置完成后，在任意终端直接运行即可免密登录：
   ```bash
   ssh zzysgcpserver
   ```

---

## 三、 服务端部署（BBR + Xray VLESS REALITY）

SSH 登录台湾服务器后，按顺序执行以下步骤。

### 1. 开启 BBR 拥塞控制

```bash
cat <<EOF | sudo tee /etc/sysctl.d/99-bbr.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
sudo sysctl --system
/usr/sbin/sysctl -n net.ipv4.tcp_congestion_control  # 输出 bbr 即生效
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

伪装目标（`target` / `serverNames`）建议选择**台湾周边低延迟、支持 TLS 1.3 + HTTP/2、国内可直连且非烂大街**的正规域名（如 `www.asus.com`）：

```json
{
  "log": {
    "loglevel": "warning"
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

在本地电脑测试伪装回落是否正常（返回 `HTTP/1.1 200 OK` 即正常）：

```bash
curl -sI --resolve www.asus.com:443:<YOUR_SERVER_IP> https://www.asus.com/ | head -n 3
```

---

## 四、 FlClash 配置与多设备同步（Secret Gist）

### 1. FlClash 完整分流配置模板（`gcp-tw.yaml`）

替换 `<YOUR_SERVER_IP>`、`<UUID>`、`<PUBLIC_KEY>`、`<SHORT_ID>` 后即可使用。已内置 MetaCubeX 官方 `mrs` 规则集，实现**国内直连 / 海外及 AI 走台湾 / Tailscale 内网直连**，且规则集走直连拉取避免初始化卡死：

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

proxy-groups:
  - name: "节点选择"
    type: select
    proxies:
      - "GCP-TW-Reality"
      - DIRECT

  - name: "AI 服务"
    type: select
    proxies:
      - "GCP-TW-Reality"
      - "节点选择"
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

## 五、 月流量上限自动熔断（防超额扣费）

GCP 按 **UTC 自然月**（北京时间每月 1 号 08:00）统计网卡**总出站流量（TX）**。利用 `vnstat` + `systemd timer` 每 5 分钟检查一次，达到上限（如 `480 GiB`）自动停止代理服务，跨入下月自动恢复（保留 SSH 管理）：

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
SERVICES=("xray" "derper")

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
      logger -t traffic-guard "LIMIT REACHED (${TX_GIB}/${LIMIT_GIB} GiB on ${IFACE}): stopped ${svc}"
    fi
  done
else
  if [[ -f "$STATE_FILE" && "$(cat "$STATE_FILE" 2>/dev/null || true)" != "$YM" ]]; then
    rm -f "$STATE_FILE"
    for svc in "${SERVICES[@]}"; do
      if systemctl is-enabled --quiet "$svc" 2>/dev/null && ! systemctl is-active --quiet "$svc"; then
        systemctl start "$svc"
        logger -t traffic-guard "NEW MONTH (${YM}): auto-restarted ${svc}"
      fi
    done
  fi
fi
EOF
sudo chmod 755 /usr/local/sbin/traffic-guard.sh
```

### 3. 配置定时任务（每 5 分钟检查）与快捷查询命令

```bash
# systemd service & timer
cat <<'EOF' | sudo tee /etc/systemd/system/traffic-guard.service > /dev/null
[Unit]
Description=Monthly Outbound Traffic Cap Guard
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
sudo systemctl enable --now traffic-guard.timer
```

*(同时可在 `/usr/local/bin/traffic` 放置查询脚本，通过 `ssh zzysgcpserver traffic` 一键查看本月出站流量与熔断状态。)*

---

## 六、 常用维护命令

```bash
# 本地一键查看本月出站流量与熔断状态
ssh zzysgcpserver traffic

# 查看 Xray 运行状态与日志（服务端）
sudo systemctl status xray
sudo journalctl -u xray -n 50 --no-pager

# 查看流量熔断检查日志（服务端）
sudo journalctl -u traffic-guard.service -n 20 --no-pager

# 更新云端 Secret Gist 订阅（本地改完 gcp-tw.yaml 后执行，各端 FlClash 点刷新即同步）
gh gist edit <GIST_ID> gcp-tw.yaml
```
