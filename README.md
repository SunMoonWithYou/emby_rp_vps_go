<p align="center">
  <img src="banner.png" width="100%" alt="Emby 路径反向代理">
</p>

# ⚡ Emby 路径反代（emby-proxy）

> 一键部署的单文件 Go 反向代理：把 Emby/Jellyfin 的直链流量**收口到网关路径**，支持访问控制、流量统计、实时监控与数据上报。安装脚本内嵌全部源码，无需手动克隆仓库。

---

## ✨ 项目简介

`emby-proxy` 是一个用 Go 编写的轻量路径反向代理，专为 Emby / Jellyfin 服务器分流场景设计。它把形如

```
https://你的域名/https://upstream.example.com:8096/emby/...
```

的请求转发到路径中指定的上游服务器，并在转发过程中对响应体做 **绝对 URL 重写**（PlaybackInfo、m3u8、302 跳转等），确保播放器拿到的所有直链都被收口回网关，不会直连泄露源站。

安装脚本是一个自包含的 Bash 文件：内嵌 Go 源码、依赖清单与前端页面，运行时自动安装 Go 工具链、编译、注册 systemd 服务，并提供交互式管理菜单。

## 🚀 快速开始

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/SunMoonWithYou/emby_rp_vps_go/main/install.sh)
```

安装完成后访问 `http://服务器IP:端口/admin/` 进入管理后台。

### 环境要求

| 项目 | 要求                                            |
| -- | --------------------------------------------- |
| 系统 | Linux（systemd），x86_64 / arm64 / armv6l / i386 |
| 权限 | root（sudo）                                    |
| 依赖 | 自动安装 Go 1.23+（包管理器优先，失败时用官方二进制并做 SHA256 校验）   |
| 磁盘 | 编译临时空间 ≥ 120 MiB                              |

## 📖 命令行用法

```bash
sudo bash install.sh            # 交互菜单
sudo bash install.sh install    # 完整安装（可带 --port/--admin-pass/--bin/--force 等）
sudo bash install.sh update     # 仅重编译并替换二进制（--force --code-only）
sudo bash install.sh uninstall  # 卸载（--keep-config 保留配置，-y 免确认）
sudo bash install.sh status     # 服务状态
sudo bash install.sh start|stop|restart
```

常用安装参数：

```bash
--port 8520            # 监听端口（1-65535）
--admin-pass 'xxx'     # 管理后台密码（留空自动生成）
--admin-user admin     # 管理后台用户名
--bin /usr/local/bin/emby-proxy  # 自定义二进制安装路径
--force                # 跳过源码指纹比对，强制重编译
--prebuilt /path/bin   # 跳过编译，直接部署已有二进制
```

### 安全机制

- 安装/更新/卸载使用 `flock` 互斥，防止并发操作损坏数据
- 更新前自动备份数据库与 unit 文件（保留最近 3 份），启动失败自动回滚旧版本
- Go 安装包 SHA256 校验；Go 依赖版本固定并 `go mod verify`
- 首次启动后自动从 unit 中移除明文密码，改用数据库中的 bcrypt 哈希
- systemd 加固：`NoNewPrivileges`、`ProtectSystem=full`、`ProtectHome` 等

## 🧭 工作原理

```
客户端 ──> 网关(:8520)
            │  判定链：IP黑名单 → 域名守卫 → UA黑名单 → UA白名单 → 地区限制 → 上游白名单/前缀路由
            │  早筛层：蜜罐路径 / 扫描器UA / 单IP限速（独立开关）
            ▼
       /https://upstream:port/path ──转发──> 上游 Emby / CDN
            ◀── 响应改写：绝对URL / Location / Set-Cookie 统一收口回网关
```

- **路径反代**：从请求路径解析上游地址（`/https://host[:port]/...`），常见明文端口自动按 `http` 处理，其余默认 `https`
- **URL 收口**：对 JSON/文本/m3u8 等响应体做绝对 URL 与协议相对 URL 重写（>4MB 或视频/音频/图片等二进制流零读取直通，分块流边读边续、零截断）
- **DNS 防护**：上游解析结果固定后拨号（防 DNS rebinding），缓存 300s，解析失败自动回退旧结果不中断服务
- **推流转发**：视频/音频/图片主体纯转发零性能损耗；流量统计由 iptables cgroup 在内核侧计数，不经过应用层

## 🛡 访问控制（判定链）

所有规则在管理后台配置，**保存后立即生效，无需重启**：

1. **IP 黑名单 / 一键拉黑** — 自动拉黑触发蜜罐或扫描器特征的 IP
2. **访问域名守卫** — 仅白名单域名可访问；禁止 IP / localhost 直连
3. **UA 黑名单** — 内置搜索引擎/爬虫特征，可自定义关键字
4. **UA 白名单** — 空白名单全部放行；命中任一关键字即通过
5. **地区限制** — 仅允许中国大陆 IP（局域网与本机始终放行）
6. **上游域名白名单 / 前缀路由** — 限定可转发的目标站点

早筛层（独立开关，默认关闭）：蜜罐路径断连拉黑、扫描器 UA 断连（空 UA 播放器不拦截）、单 IP 令牌桶限速 + 并发上限。

## 📊 管理后台

Apple HIG 风格界面，浅色/深色主题自适应：

| 模块   | 功能                                |
| ---- | --------------------------------- |
| 概览   | 今日/累计请求、流量、实时网速、迷你趋势图             |
| 流量请求 | 请求明细（IP 来源国旗标识、客户端、上游、耗时）、CSV 导出  |
| 实时监控 | WebSocket 实时请求流 + 网速（断线自动重连）      |
| 拦截记录 | 被拦截请求明细与原因分类                      |
| 操作记录 | 后台操作审计日志                          |
| 分流收口 | 已收口/漏走统计、重写记录（IP 点击弹详情）           |
| 测速管理 | 生成一次性测速令牌，查看测速结果                  |
| 数据上报 | 对接 Telegram / 自定义 HTTP 接口，日报模板可编辑 |
| 网关设置 | 上述全部规则的配置入口                       |

## 💾 数据与日志

- 配置与统计存于 **BoltDB**（`/etc/emby-proxy/emby.db`），单文件零依赖
- 全部日志类型（拦截/操作/分流/测速/上报）统一**分批落盘**：内存缓冲 128 条或每 2 秒刷一次盘，事务批量写入；按条数上限 + 天数双过期，防止写爆
- 按日统计自动裁剪（IP/域名/UA 均有 Top-N 上限），服务重启不丢数据

## 📂 文件位置

| 路径                                       | 说明                   |
| ---------------------------------------- | -------------------- |
| `/usr/local/bin/emby-proxy`              | 二进制（可通过 `--bin` 自定义） |
| `/etc/emby-proxy/emby.db`                | 配置与统计数据              |
| `/etc/emby-proxy/backups/`               | 更新前自动备份              |
| `/etc/systemd/system/emby-proxy.service` | systemd 服务           |
| `journalctl -u emby-proxy -f`            | 查看运行日志               |

## ❓ 常见问题

**Q: 更新后服务启动失败？**  
脚本会自动回滚旧版本并打印最近日志；常见原因是端口被占用或数据库被锁，按提示排查后重试。

**Q: 前面挂了 Nginx / CDN 怎么办？**  
需回传 `X-Forwarded-For` / `X-Forwarded-Host` / `X-Forwarded-Proto`，网关仅在对端为回环/内网时采信这些头，防止伪造。

**Q: 第三方 Emby 报 403？**  
网关会对 PlaybackInfo 自动剥离 `UserId` 查询参数绕过部分第三方网关的限制。

**Q: 如何彻底卸载？**  
`sudo bash install.sh uninstall`（加 `--keep-config` 可保留配置目录）。

## 📜 License

MIT License

## ⚠️ 免责声明

本项目仅供学习与个人服务器管理使用，请遵守所在地法律法规，勿用于任何违法用途。使用本项目产生的一切后果由使用者自行承担。


