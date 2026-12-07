<p align="center">
  <img src="banner.png" width="100%" alt="Emby 路径反向代理">
</p>

# Emby 路径反代

**Emby / Jellyfin 路径反向代理网关** 

把形如 `/https://上游域名/路径` 的请求转发到上游 Emby / Jellyfin 服务器。  
自带完整的访问控制、统计后台、实时监控与一键安装脚本。

> 纯转发，不缓存媒体内容；适合作为多上游、访问控制、流量统计的统一入口。

## 特性

- **路径反代**：`/https://host/path` 或 `/http://host/path`（协议可省略，按端口自动判断）
- **前缀路由**：`/emby/** → 固定上游`，同一前缀支持多个目标随机负载
- **域名直反代（Vhost）**：访问指定域名时整站转发，无需路径前缀
- **访问控制判定链**（保存后立即生效）：
  1. IP 黑名单（精确 / CIDR）
  2. 访问域名守卫（禁止直接用 IP / localhost 访问）
  3. UA 黑名单
  4. UA 白名单
  5. 地区限制（ChinaOnly）
  6. 上游域名白名单 / 前缀路由
- **早筛层**（独立开关，默认关闭）：
  - 蜜罐路径：命中即断连并自动拉黑
  - 扫描器 UA 拦截
  - 单 IP 全局限速（令牌桶 + 并发上限）
- **直连豁免**：TMDB、Trakt、IMDb 等资料站默认不收口，客户端直连节省流量
- **管理后台**：
  - 实时请求流、流量统计、图表
  - 分流记录、拦截记录、审计日志
  - 测速链接生成
  - 配置导入导出、数据库备份
  - 日报 / 每小时上报（支持 Telegram 模板）
- **运维友好**：
  - 一键安装 / 更新 / 卸载（systemd 服务）
  - 端口热切换
  - 健康检查 `/health`
  - 源码指纹判断是否需要重编译
  - 更新失败自动回滚

## 系统要求

- Linux（systemd）
- root 权限
- 网络可访问（用于安装 Go 与依赖）
- 磁盘空间 ≥ 120 MiB（编译时）

脚本会自动检测并安装 Go（要求 ≥ 1.23），支持 apt / dnf / yum / pacman / apk，失败时回退到官方二进制。

## 快速安装

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/SunMoonWithYou/emby_rp_vps_go/main/install.sh)
```

安装完成后会显示管理后台地址与初始密码。

### 常用命令

| 命令                             | 说明                                  |
| -------------------------------- | ------------------------------------- |
| `sudo bash install.sh`           | 打开安装管理菜单                      |
| `sudo bash install.sh install`   | 安装 / 重新安装                       |
| `sudo bash install.sh update`    | 仅更新二进制                          |
| `sudo bash install.sh status`    | 查看服务状态                          |
| `sudo bash install.sh restart`   | 重启服务                              |
| `sudo bash install.sh uninstall` | 卸载（可加 `--keep-config` 保留配置） |

### 安装参数

Bash

```
sudo bash install.sh install \
  --port 8520 \
  --admin-user admin \
  --admin-pass '你的密码' \
  --bin /usr/local/bin/emby-proxy
```

## 使用方式

安装后访问首页即可看到示例：

文本

```
http://你的IP:8520/https://上游域名/路径
http://你的IP:8520/http://192.168.1.10:8096/emby/Items?api_key=xxx
```

- 协议前缀可省略，按端口自动选择 http / https
- 支持查询参数与 WebSocket
- 目标需在「上游域名白名单」中（若已启用）

## 管理后台

默认地址：

文本

```
http://你的IP:8520/admin/
```

主要功能：

- 概览与流量图表
- 实时请求监控
- 规则测试（判定链可视化）
- 黑名单 / 白名单 / 前缀路由 / Vhost 路由
- 上报与日报配置
  - 上报后台项目：https://github.com/SunMoonWithYou/embypanel
- 测速链接管理
- 配置导入导出与备份

首次登录密码在安装时显示，后续可在后台修改。

## 配置与数据

| 路径                                     | 说明                                  |
| ---------------------------------------- | ------------------------------------- |
| `/etc/emby-proxy/`                       | 配置目录（权限 700）                  |
| `/etc/emby-proxy/emby.db`                | BoltDB 数据库（配置、统计、密码哈希） |
| `/etc/emby-proxy/backups/`               | 自动备份（保留最近 3 份）             |
| `/usr/local/bin/emby-proxy`              | 二进制文件                            |
| `/etc/systemd/system/emby-proxy.service` | systemd 服务单元                      |

服务日志：

Bash

```
journalctl -u emby-proxy -f
```

## 卸载

Bash

```
# 完全卸载（删除程序、配置、数据库）
sudo bash install.sh uninstall

# 保留配置
sudo bash install.sh uninstall --keep-config
```

## 常见问题

**Q：端口被占用怎么办？**
 安装时会提示，可换端口，或在菜单中重新安装时指定新端口。

**Q：更新后服务起不来？**
 脚本会尝试自动回滚旧版本。可查看日志：

Bash

```
journalctl -u emby-proxy -n 80 --no-pager
```

**Q：如何只更新程序不改配置？**
 使用 `update` 或 `install --code-only`。

**Q：管理密码忘了？**
 可重新安装（数据库存在时会沿用已有密码哈希）。也可直接操作数据库（不推荐）。

## 项目结构说明

本仓库的 `install.sh` 是自包含的安装脚本：
 内部嵌入了完整的 Go 源码（`main.go` + `admin.html` 等），运行时自动编译、安装依赖并注册 systemd 服务。无需单独克隆源码即可一键部署。

## 许可证

请根据实际仓库许可证补充。

如果这个脚本对你有帮助，欢迎 Star。
