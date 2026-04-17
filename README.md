# residential_isp

面向 **住宅 IP / 运营商网络** 场景的 **Clash 系客户端** 配置模板。

## 内容说明

| 文件 | 说明 |
|------|------|
| `config.yaml` | 主配置：混合端口、SOCKS5 上游、策略组与分流规则 |
| `GeoIP.dat` / `GeoSite.dat` | 地理与域名规则库（供 `GEOIP` 等规则使用） |

策略为 **规则模式**：内网、常见国内站点与服务走直连（`🎯 不用代理`），其余流量走代理组 `PROXY`。

## 使用前请修改

1. 在 `config.yaml` 的 `proxies` 中填写你的 **服务器地址、端口、用户名、密码**（替换 `<your server ip>` 等占位符）。
2. 按需调整 `mixed-port`（默认 `18080`）及 `allow-lan`。
3. 在 Clash / mihomo 等客户端中 **指定本目录下的 `config.yaml`** 作为配置文件启动。
