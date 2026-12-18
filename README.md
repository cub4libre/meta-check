# meta-check

自维护 Clash Meta 订阅转换模板（**29 策略组 + 8 节点组**）。

## 远程配置

```text
https://raw.githubusercontent.com/cub4libre/meta-check/main/new-meta.ini
```

内含 `clash_rule_base` → `base-meta.yaml`。

## 两种「手动」别搞混

| 组 | 类型 | 作用 |
|---|---|---|
| `🧭 全部节点` | 节点组 | 列出所有节点，**用来钉死某一个节点** |
| `🚀 手动选择` | 策略组 | GFW / 自定义代理补丁的出口；默认再指向 `🧭 全部节点` |

## 节点组（8）

| 组 | 作用 |
|---|---|
| `🧭 全部节点` | 全节点 select |
| `♻️ 自动选择` | 全节点 url-test（间隔/容差 300,300） |
| `🇭🇰 HK` `🇹🇼 TW` `🇯🇵 JP` `🇸🇬 SG` `🇺🇸 US` | 地区 url-test |
| `🧊 冷门节点` | 非五区 url-test |

## 策略组默认出口（29）

| 策略组 | 默认 |
|---|---|
| 腾讯会议 | DIRECT |
| 国内应用 | DIRECT |
| Apple / Telegram / 即时通讯 / 社交媒体 / YouTube / TikTok / Instagram / X / GitHub / 测速工具 / TradingView / Google / cloudflare / Microsoft | US |
| AI / OKX / Bybit | JP |
| Netflix / Steam | HK |
| Binance / 加密货币 / 🚀手动选择 / Default | 🧭 全部节点 |
| 漏网之鱼 | Default |
| SSH/RDP | SG |
| 非标端口 | 遵循规则 |
| 遵循规则 | 漏网之鱼 |

> `nbstream.binance.com` 等直播 WS 走 `geosite:binance` → `🟨 Binance`（不拆组）。  
> `awswaf.com` / `online-metrix.net` / `bblivestream.com` 经 `rules/binance-extra.yaml` 一并进 Binance，避免领盾与主站出口不一致弹验证。

## 上传 GitHub 时请包含

- `new-meta.ini` / `base-meta.yaml`
- `rules/cn-apps.yaml` / `binance-extra.yaml` / `ssh-rdp-ports.yaml` / `tencent-meeting.yaml` / `tradingview.yaml`
