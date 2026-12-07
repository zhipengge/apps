# 家庭影音服务器搭建与运维手册（牧云音乐）

> 版本：v2（2026-12-07）· 适配牧云音乐 1.0（iOS 17+）与网关接口契约 1.2+
>
> 在线版本：<https://github.com/zhipengge/apps/blob/main/muyunmusic/NAS-DEPLOY.md>
>
> 本文是 App 内「设置 → 家庭影音配置 → 家庭影音服务器搭建方案」的完整版：
> 从选机器、挂目录、部署网关，到 App 连接、接口契约、验收与排错，都给可照抄的命令。
> App 内那一页只放三步摘要，真正的判据都在这里。

---

## 0. 先确认边界（读前必看）

**适合：**

- 音乐文件在**自己的 NAS** 上，手机与 NAS 在同一个家庭局域网；
- 想用手机播放 NAS 上的无损/高品质文件，并保留本地缓存、歌词、封面；
- 接受「只在家里用」，不需要在外网访问。

**不适合：**

- 想把网关暴露到公网、给朋友开账号、做多租户；
- 想让网关替你抓第三方平台曲库（平台账号、平台曲库都不碰）；
- 想用它替代 NAS 自带的媒体服务器（Jellyfin / Plex 等）。

网关只做五件事：**索引本地目录、统一搜索、按文件返回直链与 Range、提供导入清单、可选转发分享**。
它不是内容服务，不保存任何平台账号，也不做平台聚合。

### App 侧的请求纪律（决定了网关不需要防御什么）

| 纪律 | 含义 |
|---|---|
| 只有用户动作才发请求 | 搜索、测试连接、进分享页、点播放/下载/分享；页面加载本身零请求 |
| 不自动发现、不后台探测 | 没有 mDNS/bonjour/SSDP/UDP 广播；App 不知道局域网里有什么设备 |
| 地址留空 = 完全本地 | 在线搜索区、分享区整块隐藏，运行时零外部请求 |
| 只认同源 | 响应里的媒体地址必须是相对路径，或与配置地址**同 host 同 port**；其余丢弃并计数 |
| 不采用服务器给的 base | `/api/v1/client` 响应里的 `server.base` 不会被用来发请求——防止服务器把 App 引向别的 host |

所以网关可以**没有鉴权**：它只该在家庭局域网里，靠网络边界而不是登录来保护。

---

## 1. 兼容性矩阵

| 能力 | 端点 | 网关版本 | App 行为 |
|---|---|---|---|
| 测试连接 | `GET /api/v1/status` | 1.0+ | 有 `gatewayVersion` 或 `ok:true` 即算自家网关 |
| 统一搜索（契约） | `GET /api/v1/search` | 1.0+ | 解析 `muYunSearch/1`；短于 90 秒的片段会被 App 过滤并计数 |
| 清单导入 | `GET /api/v1/manifest` | 1.0+ | 解析 `muYunImport/1`；条目级失败只跳过该条 |
| 文件与 Range | `GET /media/<path>` | 1.0+ | 流播放、下载都走它；Range 决定拖动进度是否顺 |
| 外接音源代理 | `GET /relay/<meting>` | 1.0+ | 仅当返回地址仍在本网关域名下才接受 |
| 能力发现（可选增强） | `GET /api/v1/client` | MediaServer 契约 | 解析 `mediaserver/client/1`；失败回落 status，不影响可用性 |
| 一体化搜索（可选增强） | `GET /api/v1/client/search` | MediaServer 契约 | 优先调用；404/405/501 或 2xx 非 `muYunSearch/1` 回落 `/api/v1/search` |
| 歌曲分享 | `POST /api/v1/share` | **1.2.0+** | 网关未实装（404/501）时提示「暂不在服务范围内」，其余功能不受影响 |
| 分享列表 | `GET /api/v1/shared` | **1.2.0+** | 解析 `muYunShared/1`；离源地址丢弃 |

> 只做基础契约（1.0）也能完整使用搜索、播放、下载、导入；分享是可选增强。
> `status` 的 `gatewayVersion` 是判断版本的最快方式，建议网关一直返回。

---

## 2. 硬件、系统与依赖

| 项 | 最低 | 建议 |
|---|---|---|
| 设备 | 群晖/威联通/绿联/极空间等 NAS，或一台常开的小主机 | 有线连接的 NAS |
| CPU | x86_64 或 ARM64，1 核 | 2 核 |
| 内存 | 512 MB 可用 | 1 GB 以上 |
| 音乐存储 | 按曲库实际大小 | 独立卷；预留 10% 空间 |
| 数据目录 | 100 MB | 1 GB（索引、分享文件、临时文件） |
| 系统 | 支持 Docker 20.10+ / Compose v2 的 Linux NAS | 官方最新固件 |
| 可选 | Python 3.11+（直接跑源码时） | — |

网关进程本身很小；真正占资源的是**音乐文件读取、封面解码与 ffprobe 探测**，不是搜索逻辑。

### 必须装好

- `ffprobe`：读时长/码率/标签；部分媒体元数据依赖它；
- `ffmpeg`：可选，需要生成占位/转码时才用；
- `curl`：部署验收（本文所有验收命令都用它）；
- Docker + Docker Compose（推荐），或按发行包说明直接运行二进制。

> 镜像名 / 二进制名以实际发行包为准。本文用 `<gateway-image>` 和 `muyun-gateway`
> 作为占位，不要原样当成已发布镜像；网关仓库发布后，镜像与源码地址会经支持页给出。

---

## 3. 网络与端口

1. **固定地址**：给 NAS 设静态 IP，或在路由器做 DHCP 地址保留。
   App 保存的是完整地址（如 `http://192.168.31.6:8080`）；IP 变了要在设置里改。
2. **端口**：默认 `8080/tcp`。被占用时换一个，App 地址同步改。
3. **只开局域网**：防火墙只允许家庭网段（如 `192.168.31.0/24`）。
4. **不要做**：路由器端口映射、UPnP、公网 DDNS、把网关反代到公网。
   网关**没有鉴权**，暴露公网等于把音乐目录交给整个互联网。
5. **不需要 HTTPS**：App 对用户自填地址允许 http（ATS 例外只为此设置）；
   局域网内不做证书。
6. **手机与 NAS 不要跨 VLAN / 访客网络 / AP 隔离**；必须跨时先放行对应网段，
   并确认路由器没有开启「客户端隔离」。

### 防火墙示例

```bash
# ufw（Debian/Ubuntu 系）
sudo ufw allow from 192.168.31.0/24 to any port 8080 proto tcp

# firewalld（RHEL 系）
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.31.0/24" port port="8080" protocol="tcp" accept'
sudo firewall-cmd --reload
```

群晖 / 威联通：在「安全性 → 防火墙」里新建规则，动作「允许」，来源选内网网段，
端口填 `8080`，并把默认拒绝策略保留——不要为了方便临时全放行。

### 验收

```bash
curl -sf http://<NAS-IP>:8080/api/v1/status | head -c 400; echo
```

应返回 JSON；`ok:true` 或带 `gatewayVersion` 都算通过。

---

## 4. 存储与目录

### 4.1 两个目录

| 挂载 | 权限 | 用途 |
|---|---|---|
| `/music` | **只读** | 音乐、歌词、封面；网关只读不写 |
| `/data` | 可写 | 索引、分享文件、临时文件；不要和音乐目录混在一起 |

不要把 `/music` 挂成可写：网关不需要改你的音乐文件，只读能避免误删/误改；
即使网关有 bug，也只读不动原文件。

### 4.2 推荐布局

```text
/volume1/music/
├── 专辑或歌手目录/
│   ├── 01.flac              ← 音频
│   ├── 01.lrc               ← 同名歌词（可选，优先于内嵌）
│   ├── cover.jpg            ← 同名封面（可选，内嵌图优先）
│   └── 02.mp3
└── ...
```

约定：

- 歌词文件与音频**同名同目录**，扩展名 `.lrc`；
- 封面优先读音频内嵌图，其次同目录 `cover.jpg` / `folder.jpg`；
- 文件名建议 `01 - 歌名.flac`；支持中文/空格，但避免 `? * : " < > |` 等字符；
- 目录层级不限；网关负责递归索引；
- 曲库很大时首次索引会慢，属正常；索引完成后搜索应立即返回。

### 4.3 索引时应跳过的东西

网关递归扫描时建议忽略以下目录/文件，否则索引里会出现垃圾条目：

- 系统回收站：`#recycle`、`@Recycle`、`$RECYCLE.BIN`；
- 群晖缩略图/索引缓存：`@eaDir`、`@thumb`；
- macOS 附加文件：`.DS_Store`、`._*`、`.Spotlight-V100`、`.Trashes`；
- 临时下载：`*.tmp`、`*.part`、`*.crdownload`；
- 隐藏目录（以 `.` 开头）与空目录。

如果网关版本没有内置排除规则，把音乐目录整理成「只放音乐/歌词/封面」最省事。

### 4.4 容量

- 1000 首无损约 25–35 GB；索引与封面缓存通常几百 MB；
- 分享文件落 `/data/shared/`，和自有曲库隔离；定期清理不需要的分享；
- 音乐请自行做 NAS 快照/备份；网关不是备份工具。

### 4.5 权限

- 容器默认以镜像内用户运行；如 NAS 的共享目录要求 UID/GID，按发行包说明设置
  `PUID` / `PGID`（没有该变量就保持默认）；
- 确保 `/data` 对运行用户可写；`/music` 至少可读 + 可进入目录；
- 不要用 root 跑长期服务；
- 软链接（symlink）指向 `/music` 之外时，确认网关会做路径收口，避免顺着链接读遍全盘。

---

## 5. 部署

### 5.1 Docker Compose（推荐）

在 NAS 上新建 `docker-compose.yml`：

```yaml
services:
  muyun-gateway:
    image: <gateway-image>:1.2.0          # 换成你的发行镜像
    container_name: muyun-gateway
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - /volume1/music:/music:ro
      - /volume1/docker/muyun-gateway:/data
    environment:
      TZ: Asia/Shanghai
      MUSIC_ROOT: /music
      DATA_DIR: /data
      # 分享上传上限（App 侧单曲上限 300MB）；按发行包变量名调整
      NAS_SHARE_MAX_MB: "300"
    security_opt:
      - no-new-privileges:true
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://127.0.0.1:8080/api/v1/status"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s
```

启动与检查：

```bash
docker compose up -d
docker compose ps
docker compose logs -f --tail=100
```

首次启动会索引 `/music`；索引完成前搜索可能为空。`healthcheck` 里的 `start_period`
给首次索引留时间，避免容器被误判为不健康而反复重启。

### 5.2 群晖（Container Manager）

1. 套件中心安装 **Container Manager**（旧版 DSM 叫 Docker）；
2. 打开「项目 → 新增」→ 选择「创建 docker-compose.yml」→ 粘贴上面的 Compose；
3. 项目目录选 `/volume1/docker/muyun-gateway`（数据目录与项目目录可以在一起）；
4. 启动项目；在「容器」里确认状态为 running；
5. 防火墙按 §3 放行内网到 `8080`；
6. 浏览器访问 `http://<NAS-IP>:8080/api/v1/status` 验收。

要点：

- 音乐共享目录映射时勾 **只读**；
- 若 DSM 开了「自动封锁」，确认没有把手机网段误封；
- 不要用「反向代理」把该端口映射到公网。

### 5.3 威联通（Container Station）

1. Container Station →「应用程序」→「创建」；
2. 粘贴 Compose（YAML 模式），卷路径改成 QNAP 的实际路径，如
   `/share/Multimedia/Music:/music:ro`、`/share/Container/muyun-gateway:/data`；
3. 启动后看「容器」日志，确认索引开始与 HTTP 监听；
4. 在「安全 → 防火墙」只放行内网网段到 `8080`。

### 5.4 绿联 / 极空间

两家都提供 Docker/Compose 入口，做法相同：

- 绿联：Docker →「项目」→ 导入 Compose；
- 极空间：Docker →「容器」→「自定义」→ Compose；
- 卷路径按各自共享目录名调整，保持 `/music:ro` 与 `/data` 两条；
- 启动后同网段 `curl /api/v1/status` 验收。

### 5.5 二进制 + systemd（小主机 / 能 ssh 的 NAS）

```ini
# /etc/systemd/system/muyun-gateway.service
[Unit]
Description=MuYun Music NAS gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=muyun
Group=muyun
WorkingDirectory=/opt/muyun-gateway
ExecStart=/opt/muyun-gateway/muyun-gateway --root /srv/music --data /var/lib/muyun-gateway --port 8080
Restart=on-failure
RestartSec=5
ReadOnlyPaths=/srv/music
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now muyun-gateway
sudo systemctl status muyun-gateway --no-pager
journalctl -u muyun-gateway -n 100 --no-pager
```

如果直接跑 Python 源码，按源码仓库 README 的启动命令；依赖 Python 3.11+。
不论哪种方式，都用 systemd / NAS 的任务计划托管，退出后自动重启。

### 5.6 反向代理 + 路径前缀（可选）

如果 NAS 上已有 nginx，想把网关放在 `http://nas/muyun/` 下（App 支持带路径前缀的地址）：

```nginx
location /muyun/ {
    proxy_pass http://127.0.0.1:8080/;          # 末尾斜杠：剥掉 /muyun/ 前缀
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Range $http_range;          # Range 必须透传，否则拖动进度失效
    proxy_set_header If-Range $http_if_range;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_read_timeout 300s;
    client_max_body_size 400m;                   # 分享上传（App 单曲上限 300MB）
}
```

然后在 App 里填 `http://<NAS-IP>/muyun/`（或 `.../muyun`，App 会按相对路径解析）。
注意：

- `proxy_pass` 末尾的 `/` 不能少，否则网关会收到 `/muyun/api/v1/...`；
- 反代后仍只监听内网，不要把这台 nginx 暴露公网；
- 若 nginx 开了 gzip，别对音频响应压缩（媒体本身已压缩，gzip 只会浪费 CPU）。

### 5.7 升级与回滚

```bash
# 升级（Compose）
docker compose pull
docker compose up -d

# 回滚：把 image tag 改回上一版再 up -d
docker compose up -d
```

升级后先 `curl /api/v1/status` 确认 `gatewayVersion`；再看搜索与 Range 是否正常。
`/data` 目录保持向后兼容，升级不需要清空索引（首次可能触发增量重建，属正常）。

---

## 6. 首次启动与索引验收

1. 看日志：`docker compose logs -f --tail=100` 或 `journalctl -u muyun-gateway -f`；
2. 等索引结束（大曲库首次可能几分钟）；日志里应出现扫描完成/条目数；
3. 验收状态：`curl -s http://<NAS-IP>:8080/api/v1/status`；
4. 验收搜索：

```bash
curl -sG 'http://<NAS-IP>:8080/api/v1/search' \
  --data-urlencode 'q=冬日' --data 'limit=5' --data 'type=song'
```

应看到 `format: "muYunSearch/1"` 与 `results` 数组；
搜索不到常见原因：目录没挂对、权限不足、索引未完成、文件名编码（乱码目录名）。

5. 验收媒体与 Range：

```bash
curl -sI -H 'Range: bytes=0-1023' 'http://<NAS-IP>:8080/media/<path>'
```

应返回 `206 Partial Content`、`Content-Range`、`Accept-Ranges: bytes`。
返回 `200` 全文也可以播，但拖动进度可能不顺。

---

## 7. App 端连接与行为

### 7.1 添加服务器

1. 牧云音乐 → **设置 → 家庭影音配置 → 音乐服务器**；
2. 点「添加」填 `http://<NAS-IP>:8080`；
   - 可以带尾斜杠，也可以带路径前缀（如 `http://nas/muyun`）；
   - 粘贴 `.../api/v1/manifest` 这类链接时 App 会自动剥掉已知端点尾缀；
3. 点 **测试连接**：
   - 绿「连接成功」：网关在线；
   - 红字按 §11 排错表判断；
4. 可添加**多台**服务器：搜索页默认并行合并，按添加顺序拼接，按服务器+条目去重；
   每台独立测试连接，单台失败不影响其他台。

### 7.2 扫码绑定（可选）

设置页「扫码」识别二维码里的 http(s) 地址，命中即添加并自动测试连接。
扫码识别在手机本机完成，相机数据不上传。

### 7.3 搜索与播放

- 搜索页输入关键词：本机结果在前，服务器结果在后；
- 点一条结果 = 在线播放（`/media` 流式 + Range）；
- 右滑一条结果 = 下载到曲库（走 URL 导入同一生命周期，落地后原地转本地行）；
- 播放页可拖动进度；拖动是否顺取决于 `/media` 的 Range 支持；
- 短于 90 秒的片段会被 App 过滤并显示「N 条短于 90 秒的结果已忽略」；
- 封面/歌词是懒加载：缺失时 App 静默显示无封面/无歌词，不报错。

### 7.4 下载与缓存

- 下载到曲库 = 拉完整文件并转本地行；
- 在线播放时 App 侧会做网络缓存（`NetCache/`），与网关无关；
- 「缓存到服务器」这个能力**不存在**：服务器侧怎么存是网关自己的事。

### 7.5 分享

- 播放页分享键 = 把当前曲推给服务器；
- 本地曲/已缓存曲：multipart 上传文件本体（单曲上限 300MB）；
- 未落地的网络曲：转发同源 URL（先过平台域红线，平台地址不会被递给服务器去抓）；
- 曲库「分享」段进页/下拉才拉分享列表；每行显示曲名、分享人、分享时间。

---

## 8. 接口契约

App 只按下面这些端点工作。**所有媒体 URL 必须同源**：相对路径，或与配置地址
**同 host、同 port** 的绝对 http(s) 地址；其他主机的 URL 会被 App 丢弃并计数，
平台域名还会被红线名单再拦一次。

> 路径按 RFC 3986 相对解析：配置地址带尾斜杠时保留前缀，不带时替换末段。
> 建议网关同时接受「带前缀」和「根路径」两种部署，反代场景按 §5.6 处理。

### 8.1 `GET /api/v1/status`

```json
{
  "ok": true,
  "gatewayVersion": "1.2.0",
  "counts": { "audio": 133 },
  "online": { "sources": 0 }
}
```

- `gatewayVersion` 可选（字符串或数字都认）；没有版本但 `ok:true` 也算自家网关；
- 200 但既无 `gatewayVersion` 也无 `ok:true`：App 判「端口上是别的服务」；
- 非 JSON：判响应不合规；
- `counts.audio` 用于设置页显示曲库数（可选）。

### 8.2 `GET /api/v1/client`（可选增强）

```json
{
  "format": "mediaserver/client/1",
  "server": { "name": "牧云 NAS", "version": "1.4.0" },
  "auth": { "role": "admin", "admin": true },
  "capabilities": { "search": true, "share": true },
  "sources": {
    "online": [{ "id": "netease", "name": "在线源 A", "default": true }],
    "defaults": ["local", "netease"],
    "searchSources": ["local", "netease"]
  }
}
```

- App 只取展示/能力信息，**不采用响应里的 `server.base` 来发请求**；
- 解析失败不是错误：测试连接回落 `/api/v1/status`，搜索回落契约端点。

### 8.3 `GET /api/v1/client/search`（可选增强）

`?q=<关键词>&type=song&limit=<n>&offset=<n>[&sources=<id,id>]`

- 响应格式与 8.4 相同（`muYunSearch/1`）；
- App 优先调用它；**404/405/501 或 2xx 但格式不认** → 自动回落 `/api/v1/search`；
- **400/401/403/5xx 不回落**，错误原样透传给用户；
- 聚合只应发生在服务器侧；App 不做平台源聚合，也不显示平台名。

### 8.4 `GET /api/v1/search`

`?q=<关键词>&type=song&limit=<n>[&offset=<n>]`

```json
{
  "format": "muYunSearch/1",
  "results": [
    {
      "id": "local-0001",
      "title": "冬日之光",
      "artist": "Minimax",
      "album": "冬日之光",
      "duration": 202,
      "playUrl": "/media/%E5%86%AC%E6%97%A5%E4%B9%8B%E5%85%89.flac",
      "download": "/media/%E5%86%AC%E6%97%A5%E4%B9%8B%E5%85%89.flac",
      "cover": "/media/cover.jpg",
      "lyricsUrl": "/media/%E5%86%AC%E6%97%A5%E4%B9%8B%E5%85%89.lrc",
      "source": "local",
      "quality": "flac",
      "kind": "audio",
      "type": "song"
    }
  ],
  "total": 1
}
```

字段规则：

| 字段 | 必填 | 说明 |
|---|---|---|
| `format` | 是 | 固定 `muYunSearch/1` |
| `results` | 是 | 数组；空数组合法 |
| `playUrl` / `url` | 是（二选一） | 播放地址；同源 |
| `download` | 否 | 下载直链；缺省 = `playUrl` |
| `title` | 否 | 缺失时 App 用 id/URL 回显 |
| `artist` / `album` | 否 | 展示用 |
| `duration` | 否 | 秒；数字或数字字符串都接受；`>0 且 ≤90` 会被 App 当片段过滤 |
| `cover` | 否 | 同源封面；懒加载 |
| `lyricsUrl` | 否 | 同源 LRC；懒加载 |
| `source` / `sourceName` | 否 | 展示用来源标签；平台名不要直接给 App |
| `quality` | 否 | 音质角标（如 `flac`/`320k`） |
| `kind` / `type` | 否 | 有值时必须是 `audio` / `song`；否则该条被当非音频跳过 |
| `total` | 否 | 供「加载更多」判断；缺省时 App 按本页条数猜 |

分页：`limit` App 取 1–100（默认 30）；`offset` 首次为 0 时不带参数，之后按上一页
**原始条数**（含被过滤的条目）递增。App 会对同页重复条目去重。

一条没有有效 `playUrl` 的记录会被计入丢弃，不会让整个响应失败。

### 8.5 `GET /api/v1/manifest`

供「按 URL 导入」整单导入，固定 schema：

```json
{
  "schema": "muYunImport/1",
  "tracks": [
    {
      "url": "http://192.168.31.6:8080/media/a.flac",
      "title": "歌名",
      "artist": "歌手",
      "album": "专辑",
      "duration": 202,
      "cover": "http://192.168.31.6:8080/media/a.jpg",
      "tags": ["flac", "16bit"]
    }
  ]
}
```

- `schema` 必须是 `muYunImport/1`；更高 major 整单拒绝；
- `tracks` 必须是非空数组；
- 条目级失败只跳过该条，不拖垮整单；
- 平台域名条目会被拒收（与搜索同一红线）；
- `url` 与 `cover` 用绝对地址最稳；App 会按配置地址解析同名路径。

### 8.6 `GET /media/<path>`

- 返回音乐/歌词/封面文件本体；
- **必须支持 `Range`**（`Range: bytes=0-`），返回 `206 Partial Content`、
  `Content-Range`、`Accept-Ranges: bytes`；
- 不支持 Range 也能播，但拖动进度会回退/卡顿；
- 正确设置 `Content-Type`、`Content-Length`；
- 路径穿越防护（拒绝 `..`、绝对路径逃逸、软链接逃逸）；
- 同源；不要 302 到第三方 CDN（App 会丢弃跨 host 地址）。

### 8.7 `GET /relay/<meting>`（外接音源代理）

- 可选：把上游音源代理成**本网关域名下**的二进制流；
- App 只认同源地址；上游平台地址不能直接交给 App；
- 支持 Range 更好；
- 上游失败时返回错误，不要返回 30 秒静音/截断文件冒充成功
  （App 对截断/占位零防御，这是明确的产品决定）。

### 8.8 `POST /api/v1/share`（网关 1.2.0+）

两种请求：

**本地曲：multipart/form-data**

- 文件字段：`file`（音频文件本体）；
- 文本字段：`kind=file`、`title`、`artist`、`duration`、`from`；
- 服务端落 `/data/shared/`，返回 2xx（body 可简答；`{"error": "..."}` 会透传给用户）；
- 单曲上限 300MB；超过时 App 侧先拒绝，服务端也建议返回 413。

```bash
curl -sS -X POST http://<NAS-IP>:8080/api/v1/share \
  -F kind=file -F title=歌名 -F artist=歌手 -F duration=202 -F from=昵称 \
  -F file=@song.flac
```

**网络曲：application/json**

```json
{ "kind": "url", "url": "http://<同源>/relay/...", "title": "歌名", "artist": "歌手", "from": "昵称" }
```

- `url` 必须同源；App 在发出前已过红线名单；
- 服务端不要把这个 URL 再交给第三方平台去抓。

### 8.9 `GET /api/v1/shared`（网关 1.2.0+）

```json
{
  "format": "muYunShared/1",
  "items": [
    {
      "id": "share-0001",
      "title": "歌名",
      "artist": "歌手",
      "duration": 202,
      "playUrl": "/media/shared/share-0001.flac",
      "cover": "/media/shared/share-0001.jpg",
      "from": "分享人昵称",
      "sharedAt": 1732000000
    }
  ]
}
```

- `sharedAt`：epoch 秒（也接受 ISO8601 字符串）；解析不出时 App 显示「未知时间」；
- `playUrl` / `cover` 同源；
- 旧网关没有这两个分享端点时：测试连接仍绿、搜索仍可用，只有分享提示
  「暂不在服务范围内」——这是设计好的降级，不是故障。

### 8.10 错误与状态码约定

| 场景 | 建议响应 | App 行为 |
|---|---|---|
| 端点未实装 | 404 或 501 | 能力回退（搜索回落契约；分享=「暂不在服务范围」） |
| 参数错误/鉴权失败 | 400/401/403 | 原样报错，不回落 |
| 服务端异常 | 5xx | 原样报错，不回落 |
| 业务错误 | 4xx/5xx + `{"error":"code"}` | `error` 字符串透传到提示 |
| 结果为空 | 200 + `results: []` | 显示空结果，不报错 |

---

## 9. 运维

### 9.1 日志

- 容器：`docker compose logs -f --tail=200`（已在 Compose 里限 10MB×3）；
- systemd：`journalctl -u muyun-gateway -n 200 --no-pager`；
- 关注：索引开始/结束、条目数、探测失败、Range 416、分享写入失败。

### 9.2 监控

- Compose `healthcheck` 每 30s 打一次 `/api/v1/status`；
- 外部可用 Uptime Kuma 等自建监控，只在内网探测，不要暴露公网；
- NAS 自身的磁盘/温度告警比网关监控更重要。

### 9.3 备份与迁移

- 备份 `/data`（索引、分享文件、配置）；`/music` 不需要网关备份；
- 迁移到新 NAS：恢复 `/data`，重新映射 `/music`，更新 App 里的地址；
- 升级前保留上一版镜像 tag，出问题可回滚。

### 9.4 容量与性能

- 首次索引是一次性成本；之后再启动应走增量；
- 曲库很大时，给 `/data` 放 SSD 能明显加快索引与封面读取；
- 封面建议生成/缓存缩略图，避免列表页反复解大图；
- ffprobe 并发不要开太大（机械盘上 2–4 并发足够），否则索引会互相拖慢；
- `/media` 的 Range 与 `Content-Length` 正确是拖动顺滑的前提；
- 不要在网关里做实时转码（NAS CPU 吃不消）；转码应在导入前离线完成。

### 9.5 安全加固清单

- [ ] 没有公网端口映射 / UPnP / DDNS；
- [ ] 防火墙只放行内网网段；
- [ ] `/music` 只读；
- [ ] 不以 root 运行；
- [ ] `/data` 权限最小化；
- [ ] 不配置任何平台账号；
- [ ] 分享目录定期清理；
- [ ] 固件/容器镜像有更新渠道。

---

## 10. 验收清单

### 10.1 命令行（NAS 同网段电脑）

```bash
# 1. 状态
curl -s http://<NAS-IP>:8080/api/v1/status

# 2. 搜索（看 format/results）
curl -sG 'http://<NAS-IP>:8080/api/v1/search' \
  --data-urlencode 'q=冬日' --data 'limit=5' --data 'type=song'

# 3. Range（应看到 206 + Content-Range）
curl -sI -H 'Range: bytes=0-1023' \
  'http://<NAS-IP>:8080/media/<path>'

# 4. 清单（可选）
curl -s http://<NAS-IP>:8080/api/v1/manifest | head -c 300; echo

# 5. 分享列表（1.2.0+）
curl -s http://<NAS-IP>:8080/api/v1/shared | head -c 300; echo

# 6. 分享上传（1.2.0+，用一首小文件）
curl -sS -X POST http://<NAS-IP>:8080/api/v1/share \
  -F kind=file -F title=测试 -F artist=测试 -F duration=60 -F from=验收 \
  -F file=@test.flac
```

### 10.2 App 侧

- [ ] 设置填地址 → 测试连接绿（多台时每台单独测）；
- [ ] 搜索出服务器结果；
- [ ] 点结果能播放，进度条时间前进；
- [ ] 拖动进度条能跳转（Range 生效）；
- [ ] 封面/歌词能显示，或明确「无歌词」而不报错；
- [ ] 右滑下载 → 曲库出现「本地歌曲」；
- [ ] 曲库「下载」段能看到状态胶囊，失败行可重试；
- [ ] 分享键可用（1.2.0+），分享列出现；
- [ ] 路由器上没有该端口的公网映射；
- [ ] 关掉 Wi-Fi 后搜索区/在线结果按设计消失或报不可达，不崩。

---

## 11. 排错

| 现象 | 多半是什么 | 怎么办 |
|---|---|---|
| 测试连接红：不可达 | 地址/端口错、网关没起、防火墙 | 同网段另一台机器 `curl /api/v1/status` |
| 测试连接红：响应非 JSON | 端口被别的服务占了（返回 HTML） | 换端口或停掉抢占服务 |
| 测试连接红：没有版本且非 ok | 端口上是个像 JSON 的别的服务 | 确认网关版本/换端口 |
| 手机启动后弹「本地网络」权限 | iOS 正常权限提示 | 允许；拒绝后在线功能会不可达 |
| 手机与 NAS 都连 Wi-Fi 但仍不可达 | 路由器开了 AP/客户端隔离，或跨 VLAN | 关隔离；手机与 NAS 放同一网段 |
| 搜索 0 结果但连接绿 | 网关没索引到文件 | 查 `/music` 挂载、索引日志、权限 |
| 搜索有结果但全是别的服务 | 端口被占/地址指向了错误设备 | 检查 IP，改端口 |
| 反代后所有端点 404 | `proxy_pass` 少了末尾 `/`（前缀没剥） | 按 §5.6 加 `/`，确认 App 填的是 `/muyun/` |
| 播放 45 秒截断 / 30 秒静音 | 网关上游拉取失败留下的占位文件 | 这是服务端行为；重拉该曲，修上游 |
| 拖动进度卡住/回退 | `/media` 不支持 Range | 服务端补 Range 与 206 |
| 某条歌词「无歌词」 | `/relay` 歌词上游失败 | 静默降级是设计；不影响播放 |
| 分享提示「暂不在服务范围」但连接绿 | 网关低于 1.2.0 | 升级到 1.2.0+ |
| 分享上传 413 | 反向代理 `client_max_body_size` 太小 | 调到 400m；App 侧单曲上限 300MB |
| 换 Wi-Fi / NAS 换 IP 后全红 | 地址里还是旧 IP | 设置页更新地址再测 |
| 封面/歌词 404 | 同源路径错 / 文件不存在 | 查路径与 MIME；App 会静默无封面/无歌词 |
| 多台服务器只有一台红 | 单台不可达/旧地址 | 单台单独测试；其余照常可用 |
| 索引很慢/CPU 高 | 首次扫描 + ffprobe | 等首次完成；限制并发；跳过垃圾目录 |

---

## 12. 隐私与合规

- 网关**没有鉴权**，只放局域网；不要暴露公网；
- 不配置任何第三方平台账号；不把平台曲库聚合进搜索；
- App 不自动发现设备、不后台探测；所有请求都由用户动作触发；
- 服务器地址留空时，在线功能区整块隐藏，运行时零外部请求；
- `/music` 只读挂载，防止网关误改文件；
- 分享文件落 `/data/shared/`，与自有曲库隔离；定期清理；
- 备份 `/data`（索引/分享）即可；音乐本身按 NAS 既有策略备份；
- App 隐私清单为零收集；相机扫码只在本机识别，本地网络权限只用于访问用户填写的地址。

---

## 13. FAQ

**Q：一定要 Docker 吗？**
不一定。单二进制 + systemd 更轻；Docker 的好处是依赖（ffprobe）与升级都省事。

**Q：可以放公网吗？**
不建议，也不支持。网关没有鉴权；要远程听歌请用 VPN 回到家里，而不是把端口映射出去。

**Q：需要 HTTPS 吗？**
局域网不需要。App 对用户自填地址允许 http；不要为此关掉 App 的 ATS 策略。

**Q：能替代 Jellyfin/Plex 吗？**
不能。网关只做搜索 + Range 取文件 + 可选的分享转发，不做转码、海报墙、字幕、多用户。

**Q：为什么 App 里看不到平台名？**
产品与合规边界：来源只认用户添加的服务器，不显示第三方平台名，App 不做聚合。

**Q：歌词/封面怎么补？**
同目录同名 `.lrc` 与 `cover.jpg`/`folder.jpg`；内嵌封面优先。缺歌词时 App 可在本机 `Documents/` 搜索同名 `.lrc`，不会联网找词。

**Q：分享文件存在哪？怎么清？**
`/data/shared/`。按需删除；它和自有曲库分开，删分享不影响曲库。

**Q：换 NAS 或换 IP 怎么办？**
恢复 `/data`、重新映射 `/music`，在 App 设置里改成新地址再测试连接。

---

## 14. 变更记录

| 版本 | 日期 | 内容 |
|---|---|---|
| v2 | 2026-12-07 | 补齐兼容矩阵、各平台部署、systemd/nginx 前缀、索引排除、Range/分页细节、分享字段、验收脚本、排错扩展、FAQ |
| v1 | 2026-11-19 | 初版：边界、硬件、目录、Compose、接口契约、排错 |

---

## 15. 一页速查

```text
NAS 固定 IP  ──  防火墙只放行 LAN:8080
/music 只读  ──  递归索引 flac/mp3/... + .lrc + cover
/data 可写   ──  索引、分享、临时文件
网关          ──  /api/v1/status /search /manifest /media /relay
                  /api/v1/client /client/search（可选增强）
                  /api/v1/share /shared（1.2.0+）
App           ──  设置填 http://IP:8080 → 测试连接 → 搜索 → 播放/下载/分享
安全          ──  不公网、不账号、不聚合平台、不自动发现
排错第一招    ──  同网段另一台机器 curl /api/v1/status
```

---

*本文与 App 内「家庭影音服务器搭建方案」同源；接口字段以 App 实际解析代码为准。*
