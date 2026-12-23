---
title: "从零开始做一个个性化的J1900软路由"
description: "一台J1900软路由，跑着 OpenClash、YunX 下载机和一块 1080p 触摸屏：记录这半个月的改造、踩坑，以及一次死机排查。"
pubDate: 2026-12-23
tags: ["软路由","OpenWrt","J1900","下载机","折腾记录"]
cover: "/covers/IMG_20261223_220251.jpg"
---

手里有一个J1900软路由，打算只是跑个ImmortalWrt，让多设备共用校园网。后来发现它 HDMI 能输出、USB 能接触摸屏，还有一块 2TB 的移动硬盘，就兼做下载机，还加了一个监控屏方便控制。

## 硬件和系统

| 项目 | 配置 |
|---|---|
| 主机 | Intel Celeron J1900（四核 2.0GHz），4GB 内存 |
| 系统 | ImmortalWrt 25.12.2 x86_64 |
| 系统盘 | 30GB SSD（扩过根分区） |
| 数据盘 | WD Elements 2TB USB 硬盘，NTFS |
| 屏幕 | 1080×2160 竖屏，单点 USB HID 触摸 |
| 路由服务 | OpenClash（mihomo）、AdGuard Home、Tailscale、Samba4、vnstat2 |

系统主要是把根分区从 300MB 扩到了 4GB，并保留了原来的数据分区。这里踩了一个 OpenWrt 的老坑：**在线 `resize2fs` 会报 `Invalid argument While trying to add group`**，最后用开机早期的 `uci-defaults` 脚本把分区映射成 loop 设备，离线跑 `resize2fs -f` 才扩成功。

## 点亮屏幕

在 OpenWrt 里直接跑图形应用不现实，所以塞了一个 Alpine chroot，装上 Mesa/EGL，用 Intel i965 的 VA-API 做硬解，`mpv --vo=gpu --gpu-context=drm --hwdec=vaapi` 播放竖屏视频当动态背景。实测 1080p H.264 硬解 CPU 只占 3% 左右。

触摸是一块单点 USB HID 屏(其实是10点，但是系统驱动不支持），原始坐标 0～4095，按屏幕方向做一下线性映射就能用。逻辑分辨率是横屏的 2160×1080，再把画面旋转到物理竖屏上。

界面没有用 Qt/Web 这些大件，就是 **PIL 画图 + mpv overlay 图层 + evdev 触摸**：静态层缓存，动态区域单独重绘，视频背景放在底下。

## 监控台

首页系统总览（CPU/内存/温度/流量/在线设备）、代理监控、Tailscale、天气日历，以及最后加的「下载机」。

下载机页后来扩展成了 6 个子页：

- **总览**：Aria2 速度、USB 容量、正在进行的复制/下载任务
- **任务**：Aria2、AList 复制任务、云析任务，支持筛选、分页、暂停/继续/删除
- **网盘**：浏览 AList 挂载目录，点选复制到 USB
- **链接解析**：输入分享链接 → 解析 → 勾选文件 → 下载
- **扫码**：AList、AriaNg、YunX 三个二维码，手机扫码直接进 Web 端
- **硬盘**：USB 硬盘 SMART 健康信息

![下载机总览页](/images/j1900-soft-router/01-overview.webp)

*下载机总览：Aria2 速度、USB 容量和网盘复制任务（预览模拟数据）*

所有交互都按触摸设计：按钮至少 60px 高，删除这类危险操作有确认弹窗，长按 1 秒切换代理开关，长时间无操作自动锁屏（PIN 以加盐哈希保存，只防误触，并不能阻止ssh操作）。

## 下载机

最初是经典三件套：**AList + Aria2 + AriaNg**。Aria2 负责 HTTP/直链，AList 挂载夸克、迅雷、百度，复制到 `/local`（即 USB 的 downloads 目录），再写了个 watcher 把文件从暂存区转存到 USB。

问题很快出现了：**AList 原生复制夸克只有 50～100KB/s，迅雷TMD只有3kb/s**，大文件完全没法用。

于是换成了 **YunX**（`mu-zi-lee/YunX-Docker` 的服务端核心）。路由器上没有 Docker，就把它放进 Alpine chroot 里用 OpenJDK 21 直接跑。原版把线程上限限制在 128，我改了 Kotlin 里的 `coerceIn(1, 256)` 和 `threads in 1..256`，顺手改了 Web 设置页，重新构建了一个 256 线程的版本。

实测速度：

| 方案 | 速度 |
|---|---|
| AList 原生复制夸克 | 50～100KB/s |
| YunX 256 线程 | 3.3～3.4MB/s 稳定，峰值 4.4～5.6MB/s |
| 双任务 × 256 线程 | 约 2.4 + 1.8 = 4.2MB/s |

双任务跑起来后，CPU 还有余量，但 iowait 到了 64% 左右，load 平均 8 点多——**瓶颈已经从 CPU 变成了 USB/NTFS 的写入**。所以这套东西不是线程开得越多越好。

## 桥接：把 YunX 接进监控台

YunX 只管下载，不懂监控台的任务队列。中间写了一个 `yunx_bridge.py`（监听 127.0.0.1:8090）：

- 扫描 AList 的 `/quake`、`/xunlei`，递归找到文件，再按名字逐层走 YunX 个人网盘目录，生成任务
- 最多同时 2 个活动任务；每个任务下载到 `/usb/<文件名>`，完成后移动到目标相对目录
- **同名文件串行**：YunX 先下到根目录，同名会互相覆盖，所以同名等待任务会排在正在跑的任务后面
- 暂停活动任务会保留名额，等待任务暂停不占名额
- 夸克 Cookie 变了才同步账号；迅雷 token 不会自动刷新，过期要手动处理
- 提供 `/tasks`、`/action`、`/sync` 给监控屏用，后来还加了 `/share/resolve`、`/share/list`、`/share/download`、`/direct`

几个细节只有实际部署才会遇到：`yunx.json` 带 BOM 时 `jsonfilter` 解析失败，最后用 `sed` 提取；YunX 保存的 `_SETTINGS` 会覆盖环境变量，改并发/线程要接口和 `start.sh` 同时改；AList 任务历史不持久化，YunX 的任务状态则存在 SQLite 和桥接状态文件里。

## 手机 WebUI、链接解析与软键盘

YunX 自带一个 WebUI（8089 端口），里面已经有「分享解析」功能。手机打开网页粘贴分享链接就能解析目录、选文件下载，这比在触摸屏上输入长链接现实得多。

但任务在 WebUI 里，监控屏看不到。于是让桥接在每次轮询 `/api/tasks` 时，把**不是桥接创建的任务**也镜像出来：

- 虚拟任务 ID 用负数，避免和桥接自增 ID 冲突
- 来源标记为 `webui` 或 `screen`，监控屏上显示 `WebUI ·` 或 `链接解析 ·`
- 暂停/继续/删除转发给 YunX，状态以 YunX 为准
- 这些任务不占桥接的并发名额，也不会被桥接移动文件

后来干脆在监控屏的下载机里也做了一个「链接解析」页：分享链接、提取码用屏幕软键盘输入，后台调桥接接口解析，支持进入文件夹、多选文件、全选本页、分页，再调 `/api/download` 加入下载。

![链接解析页](/images/j1900-soft-router/03-link.webp)

*链接解析：解析成功后直接浏览分享目录、勾选文件，再点「下载所选」*

软键盘只做基础 ASCII：大小写英文、数字、常用符号、空格、退格、清空、完成。几个用起来顺手的小巧思：

- 输入分享链接时出现一排快捷词：`https://`、`pan.quark.cn`、`pan.xunlei.com`、`pan.baidu.com`、`/s/`、`?pwd=`
- 在软键盘顶部输入框里**点文字中间可以移动光标**，之后按键/快捷词都插在光标处，退格只删光标前一个字符
- 长链接超过显示宽度时，以光标为中心开窗，两边用 `…` 表示省略
- 下载前先做安全检查：USB 剩余空间不足（预留 64MB）、与正在等待/运行/暂停的任务同名、`/usb` 根目录已有同名文件、所选文件大小写重名，都会拦截并保留勾选

![软键盘输入链接，光标停在链接中间](/images/j1900-soft-router/04-keyboard.webp)

*软键盘：点输入框里的文字可以移动光标，在长链接中间插入或修改*

做完这些之后，手机上用 WebUI、屏幕上用软键盘，两个入口都能加任务，任务最后都汇到同一个「云析」列表里。

![扫码页：AList、AriaNg、YunX 三个二维码](/images/j1900-soft-router/05-qr.webp)

*扫码页：手机连同一 Wi-Fi 就能进 AList、AriaNg 或 YunX WebUI*

## 代理流量

代理监控页最早直接读 mihomo 的 `/traffic`，但它把直连和代理流量混在一起。实际上很多流量按规则是 DIRECT，看板上的数字会明显偏高。

后来改成轮询 `/connections`，对每条连接看 `chains`：

```python
PROXY_DIRECT_CHAINS = {'DIRECT', 'REJECT', 'REJECT-DROP', 'PASS', 'REJECT-TINYGIF'}

def proxy_chains_is_proxied(chains):
    if not chains:
        return False
    vals = [x.strip().upper() for x in chains]
    return not any(v in PROXY_DIRECT_CHAINS for v in vals)
```

只对真正经过代理节点的连接做累计字节差分，直连、REJECT、PASS 全部排除。首次轮询只建基线，避免把历史累计当成瞬时峰值。WAN 总流量仍然是全部流量，不受影响。

![代理监控页：实时流量只统计代理链路](/images/j1900-soft-router/02-proxy.webp)

*代理监控：曲线和数字只反映实际走代理节点的流量（预览模拟数据）*

## 死机排查

12 月 23 日傍晚，路由器突然失联：电脑以太网还亮着，但 `192.168.1.1` 连 ARP 都不回，SSH、HTTP 全超时，只能断电重启。

排查时有两个坑：

1. **TUN 代理会骗人**。本机开着 TUN 模式，直接探测端口会出现「端口通」的假象；绑定以太网源地址（`curl --interface`、`ssh -b`）之后才确认，整机确实没响应。
2. **重启后 USB 没挂载**。硬断电把 NTFS 卷留成 dirty 状态，`ntfs3` 报 `volume is dirty and "force" flag is not set`。手动 `force` 挂载后重新启动下载机，数据都在。

日志里没有软件报错：监控屏正常切页、自动锁屏，YunX 最后一次活动是中午的下载完成，死机时没有任务在跑。内存、温度也正常。结合它是在**空闲状态**挂掉的，最可能是 J1900 这代 Bay Trail 的深 C-state 问题。

处理方式是改 `/boot/grub/grub.cfg`，在两个启动项的 kernel 参数里加上：

```
intel_idle.max_cstate=1
```

下次重启后确认 cpuidle 只剩 `POLL` 和 `C1`，之前的 C6N/C6S/C7/C7S 都禁用了。之后把硬盘接回 Windows 跑了 `chkdsk`，NTFS dirty 标记清掉，重新插回路由器可以正常自动挂载，下载机全套也恢复了。

## 后记

现在这台小主机的日常大概是：OpenClash 管代理，AdGuard 管 DNS，Samba 分享文件，监控屏在桌上跑着视频背景和实时数据，云析在后台安静地下东西。

折腾下来最大的感受是很多问题其实很基本但是对学习运维很有价值：

- 网速慢不一定是线程不够，可能是 USB/NTFS 先到瓶颈了
- 外部任务要显示在监控台，不一定需要改 YunX 源码，桥接层做个镜像就够了
- 触摸屏上的输入要少而准：快捷词、光标定位、输入前检查，比一个完整输入法有用
- 整机死机先怀疑硬件/固件，别先怪刚写的代码
