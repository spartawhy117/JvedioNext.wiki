# Docker 镜像部署与使用

> 适用于 12.1.0 起的 Linux amd64 官方镜像：浏览器打开即可使用完整媒体库，不需要启动桌面端。
>
> 只想先跑起来看看：完成阶段 1 即可，大约 10 分钟。要让扫描、抓取、整理真正转起来，再完成阶段 2。

## 开始前

- 一台 Linux x86_64 主机或 NAS，已安装 Docker 和 Docker Compose v2。
- 想好两个位置：一个放运行数据（数据库、设置、日志），一个放你的影片。两者互相独立。
- 官方镜像由 GitHub Actions 在每次发布时自动构建并推送，版本号标签与 Release 完全一致。

## 阶段 1：部署

### 1. 准备目录

需要两个宿主目录，**是否新建 `media` 取决于你有没有现成片源**：

| 目录 | 角色 | 要新建吗 |
| --- | --- | --- |
| `config` | 数据库、设置、日志 | **必须新建**，应用要往里写 |
| `media` | 你的片源 | **通常不需要**——指向现有片源目录即可；只有从零开始时才建一个空目录 |

在继续之前，先确认你属于哪种情况：

- **已有片源**（NAS / 移动硬盘上已有视频文件夹）：`media` 就是那个文件夹，**不要新建、不要移动**，后面 env 里把它指过去就行。
- **从零开始**（还没有任何视频）：建一个空目录，之后往里放片。

示例把运行数据放在 `/srv/jvedio`，片源放在 `/volume1/AV`（按你自己的实际路径替换）：

```text
/srv/jvedio/config/    # 新建：数据库、设置、日志
/volume1/AV/           # 已存在：你的片源，不动它
```

```sh
# 1) config 必须新建
mkdir -p /srv/jvedio/config
sudo chown -R 1000:1000 /srv/jvedio

# 2) media：已有片源时什么都不做（下面是「从零开始」才需要）
# mkdir -p /volume1/AV
```

对照表：

| 宿主目录 | 容器内 | 作用 | 丢了会怎样 |
| --- | --- | --- | --- |
| `config` | `/config` | 数据库、设置、日志 | 媒体库与设置全丢，必须备份 |
| `media`（你的片源目录） | `/media` | 你的片源 | 只影响播放/扫描，不会丢原件 |

> **📌 后面怎么用这两个目录**：`config` 固定挂到容器 `/config`；片源目录挂到 `/media`。库的具体路径不写进配置文件——建库时在页面的目录选择器里点选（见阶段 2）。

缓存不需要准备目录：镜像内已有匿名卷（`/cache`），删容器即自动清理。想把缓存落到宿主盘便于观察时，才需要叠加 `-f compose.cache.yaml`。

> **⚠️ config 的属主必须是运行用户**
> 容器默认以 UID/GID `1000:1000` 运行（不用 root），`config` 属主不一致会启动即失败。换其他用户时，把 env 里的 `JVEDIO_UID` / `JVEDIO_GID` 一起改。片源目录只需容器内可读，属主不必改。

### 2. 拉取镜像

```sh
docker pull ghcr.io/spartawhy117/jvedionext:12.1.1
```

- 版本号标签与 [GitHub Release](https://github.com/spartawhy117/JvedioNext/releases/latest) 一一对应；`latest` 始终指向最新正式版本。
- 部署机无法直连 GHCR（离线环境）：到 Release 页下载 `JvedioDocker_<版本>_runtime_linux-amd64.tar.gz`，导入本机：

```sh
gunzip -c JvedioDocker_12.1.1_runtime_linux-amd64.tar.gz | docker load
# 导入后镜像名是 jvedio:12.1.1，下一步 env 里照这个名字填
```

- 坚持自行构建（需要源码，仅适用于参与开发的场景）：`docker build -f deployment/docker/Dockerfile --target runtime --build-arg APP_VERSION=12.1.1 -t jvedio:12.1.1 .`

镜像自带 FFmpeg / FFprobe：宿主机不需要另装，也不需要挂载 Docker socket。

### 3. 选启动方式

两种方式任选其一，**后续步骤按你的选择走**：

| 方式 | 适合 | 需要 env 文件 | 长期维护 |
| --- | --- | --- | --- |
| **A. docker run** | 先跑起来看看、临时试用 | 否，参数写在命令里 | 升级时要手动改命令 |
| **B. compose** | 长期使用、NAS 部署 | 是 | 改 env 即可升级 |

**选 A**：直接跳到 §4A，那里有完整命令。
**选 B**：继续读 §4B，先写 env 再写 compose。

### 4. 按所选方式准备并启动

#### 4A. docker run（选 A 的读者看这里）

一条命令就能跑，镜像已内置服务器模式、目录约定、LAN 默认开启与授权根，无需任何 `-e`：

```sh
docker run -d --name jvedio \
  --user 1000:1000 -p 8080:8080 \
  -v /srv/jvedio/config:/config \
  -v /volume1/AV:/media:ro \
  ghcr.io/spartawhy117/jvedionext:12.1.1
```

镜像里已经烘好了下面三项，所以命令里不必再写：

| 内置变量 | 值 | 效果 |
| --- | --- | --- |
| `JVEDIO_LAN_MODE` | `true` | 白名单留空时自动接受本机网卡地址与主机名 |
| `JVEDIO_MEDIA_ROOTS` | `["/media"]` | 页面目录选择器的授权根，无需额外声明 |
| `JVEDIO_HOST_MODE` | `server` | 无需手动指定服务器模式 |

需要额外控制时再补 `-e`：

- 只用某个域名访问（而非任意本机地址）：`-e JVEDIO_ALLOWED_HOSTS=media.lan`，显式白名单优先于自动纳入。
- 想指定别的授权根：`-e JVEDIO_MEDIA_ROOTS='["/media","/media/av"]'`。
- 只想本机访问：`-e JVEDIO_BIND_ADDRESS=127.0.0.1`（即只映射回环，注意 `-p` 也要跟着改）。
- 缓存落到宿主盘：加 `-v /srv/jvedio/cache:/cache`。

#### 4B. compose（选 B 的读者看这里）

**第 1 步：写 env 文件。** 在部署目录（按示例是 `/srv/jvedio`）新建 `jvedio.env`，必改只有三行：

```sh
JVEDIO_IMAGE=ghcr.io/spartawhy117/jvedionext:12.1.1
JVEDIO_CONFIG_DIR=/srv/jvedio/config
JVEDIO_MEDIA_DIR=/volume1/AV          # 你的片源目录（不是新建的空目录）
```

> `JVEDIO_MEDIA_DIR` 填**片源实际所在的目录**——就是「准备目录」那节里说「不动它」的文件夹。填错会导致建库时看不到任何目录。

其余全部有默认值。需要时按需追加：

| 变量 | 什么时候才需要 |
| --- | --- |
| `JVEDIO_PORT` / `JVEDIO_UID` / `JVEDIO_GID` | 端口冲突；目录属主不是 1000 |
| `JVEDIO_MEDIA_ACCESS=rw` | 要让应用整理、写回或物理删除文件 |
| `JVEDIO_METATUBE_SERVER_URL` | 要抓取资料（不填只是抓取不可用） |
| `JVEDIO_BIND_ADDRESS=127.0.0.1` | **默认已监听全部网卡**；只想本机访问时改成这个 |
| `JVEDIO_ALLOWED_HOSTS` | 想限定只接受特定域名/IP（不填则由 LAN 模式自动纳入本机地址） |
| `JVEDIO_CACHE_HOST_DIR` | 想把缓存落到宿主盘（同时叠加 `-f compose.cache.yaml`） |
| `JVEDIO_AUTH_MODE=password` + `JVEDIO_ADMIN_SECRET` | headless 环境的固定口令（页面口令门见「访问控制」） |

> **⚠️ 保存前必须检查**
> - 两个目录路径换成你自己的**绝对路径**；离线导入的镜像把 `JVEDIO_IMAGE` 改成 `jvedio:12.1.1`。
> - 默认已是「局域网可访问 + 免登录」：绑定全部网卡，Host 白名单由 LAN 模式自动纳入本机地址。
> - 只想本机使用：加 `JVEDIO_BIND_ADDRESS=127.0.0.1`。需要口令：页面「设置 → 安全」开启。
> - 暂时不抓取资料可以不填 `JVEDIO_METATUBE_SERVER_URL`，阶段 2 再配。

**第 2 步：写 compose.yaml。** 同目录新建，内容如下（与仓库 `deployment/docker/compose.yaml` 字段等价，以仓库为准）：

```yaml
services:
  jvedio:
    image: ${JVEDIO_IMAGE:-jvedio:local}
    user: ${JVEDIO_UID:-1000}:${JVEDIO_GID:-1000}
    init: true
    read_only: true
    stop_grace_period: 45s
    ports:
      - '${JVEDIO_BIND_ADDRESS:-0.0.0.0}:${JVEDIO_PORT:-8080}:8080'
    environment:
      JVEDIO_HOST_MODE: server
      JVEDIO_DATA_DIR: /config
      JVEDIO_CACHE_DIR: /cache
      JVEDIO_LOG_DIR: /config/log
      JVEDIO_ALLOWED_HOSTS: ${JVEDIO_ALLOWED_HOSTS:-}
      JVEDIO_PUBLIC_ORIGIN: ${JVEDIO_PUBLIC_ORIGIN:-}
      JVEDIO_TRUSTED_PROXIES: ${JVEDIO_TRUSTED_PROXIES:-}
      JVEDIO_MEDIA_ROOTS: '["/media"]'
      JVEDIO_STRM_ALLOWED_ORIGINS: ${JVEDIO_STRM_ALLOWED_ORIGINS:-[]}
      JVEDIO_STRM_ALLOWED_PRIVATE_ORIGINS: ${JVEDIO_STRM_ALLOWED_PRIVATE_ORIGINS:-[]}
      # 留空 = 由页面「设置 → 安全」的口令门控制；显式填 trusted/password 则固定模式、页面不可改。
      JVEDIO_AUTH_MODE: ${JVEDIO_AUTH_MODE:-}
      JVEDIO_METATUBE_SERVER_URL: ${JVEDIO_METATUBE_SERVER_URL:-}
    volumes:
      - '${JVEDIO_CONFIG_DIR:?Set JVEDIO_CONFIG_DIR}:/config'
      # 缓存默认使用镜像内匿名卷，不必配置。想把缓存落到宿主盘时叠加 -f compose.cache.yaml。
      - '${JVEDIO_MEDIA_DIR:?Set JVEDIO_MEDIA_DIR}:/media:${JVEDIO_MEDIA_ACCESS:-ro}'
      # 多片源：取消下一行注释并按需复制
      # - /volume2/AV:/media/av:ro
    tmpfs:
      - /tmp:size=1g,mode=1777
```

> **💡 提示**：本文 compose 与仓库 `deployment/docker/compose.yaml` **字段等价**（仓库版多保留了几条解释性注释）；env 就是仓库 `.env.example` 的精简版——必改的只有开头 3 行（镜像 + 两个目录），其余全部有默认值；照抄本文即可完成部署，不需要获取源码。

### 5. 启动并验证

**选 A 的读者**：§4A 那条 `docker run` 命令执行后容器已在后台运行，直接看下面的验证。

**选 B 的读者**：先执行启动命令：

```sh
cd /srv/jvedio
docker compose --env-file jvedio.env -f compose.yaml up -d
docker compose --env-file jvedio.env -f compose.yaml ps
docker compose --env-file jvedio.env -f compose.yaml logs -f
```

验证（两种方式通用）：

1. 首次启动等几秒，浏览器打开 `http://127.0.0.1:8080` —— 默认免登录，直接进入主界面。
2. 健康检查：`curl -f http://127.0.0.1:8080/health/ready` 有响应即就绪。
3. 打不开先查「排障」一节：最常见的三个原因是本机代理劫持了 127.0.0.1、目录属主不对、Host 白名单没填。

到这里部署就完成了。下面进入日常使用。

## 阶段 2：建库、挂片源、接抓取

### 1. 新建媒体库

媒体路径**不需要写进任何配置文件**：阶段 1 把片源挂到容器 `/media` 后，后端会按挂载指纹把 `/media` 登记为授权根；页面新建媒体库时弹出目录选择器，浏览并选中服务器上的目录，确认后路径随建库请求写入后端。env 里的 `JVEDIO_MEDIA_DIR` 只决定「宿主机哪个目录挂进容器」，不是库的路径配置。

- 已有影片不需要提前整理，直接选它们所在的目录。
- 多块盘：把多个目录挂到 `/media/<名字>` 下（每个一条 `-v` 行），它们都会出现在目录选择器里。
- 换盘或重新挂载后，库会标记为**离线**，直到后端确认挂载指纹与登记时一致——这是防串盘设计，重新挂回原盘即恢复。

媒体默认以只读（`ro`）挂载：浏览、播放、收藏都没有问题；要允许应用整理、写回或物理删除文件，把 env 里的 `JVEDIO_MEDIA_ACCESS` 改成 `rw` 后重启容器。

### 2. 配置 MetaTube 抓取

标准库的资料抓取依赖一个可访问的 MetaTube 服务。两种配法任选其一：

| 配法 | 做法 | 生效时机 |
| --- | --- | --- |
| env 注入（推荐） | `JVEDIO_METATUBE_SERVER_URL=http://<metatube地址>:8080` 写进 jvedio.env | 重启容器后 |
| 页面设置 | 在设置的 MetaTube 配置里填写服务地址 | 保存后 |

不配会怎样：建库、扫描、本地浏览和播放全部正常，但抓取任务会直接失败（提示 MetaTube 未配置）。地址可以之后随时补。

### 3. 验证

- 先选一个**小目录**建库扫描，跑通整个流程再加大批量；
- 打开一部影片确认能播放；
- 触发一次抓取，确认封面与资料能补上。

### 可选：从 Windows 桌面端迁移

1. 桌面端「导出用户数据」，得到数据包；
2. 网页端导入，逐项把原 Windows 媒体根映射到 `/media` 下的目录；
3. **先把片源挂进 `/media` 再导入**——数据包不含媒体文件，只含数据库、设置与演员头像；海报、缩略图与 NFO 都是媒体旁的 sidecar，片源不在就没有海报也不能播放。

## 访问控制

按你的使用场景选一种，改 env 后重启容器（`docker compose ... up -d`）生效。

| 场景 | 配置 | 说明 |
| --- | --- | --- |
| 局域网共享（**默认**） | 什么都不改 | 绑定全部网卡；Host 白名单由 LAN 模式自动纳入本机网卡地址与主机名，局域网设备可直接打开 |
| 只允许本机 | `JVEDIO_BIND_ADDRESS=127.0.0.1` | 锁回回环地址，只有本机可访问 |
| 限定来源 | `JVEDIO_ALLOWED_HOSTS=192.168.1.10,media.lan` | 显式白名单优先于自动纳入（逗号分隔、不含协议、不支持通配符、可带端口） |
| 关闭自动白名单 | `JVEDIO_LAN_MODE=false` | 此时必须显式填 `JVEDIO_ALLOWED_HOSTS`，否则启动即失败 |
| 需要口令（NAS、共享网络） | **页面「设置 → 安全」开启口令门** | 12–1024 字符；开启与改密后所有已登录会话立即失效 |
| 口令（headless 固定） | `JVEDIO_AUTH_MODE=password` + 口令文件 + 叠加 `-f compose.password.yaml` | 环境显式设置优先于页面开关，适合无人值守部署 |
| 反向代理 | `JVEDIO_PUBLIC_ORIGIN=https://<你的域名>`，`JVEDIO_TRUSTED_PROXIES=<代理IP>`，白名单加上域名；代理转发 `X-Forwarded-*`、SSE 与 Range | 局域网直连是明文 HTTP，跨网段建议代理加 TLS |

口令模式的启动命令：

```sh
docker compose --env-file jvedio.env -f compose.yaml -f compose.password.yaml up -d
```

`compose.password.yaml` 与仓库同名文件一致：

```yaml
services:
  jvedio:
    environment:
      JVEDIO_AUTH_MODE: password
      JVEDIO_ADMIN_PASSWORD_FILE: /run/secrets/admin-password
    volumes:
      - '${JVEDIO_ADMIN_SECRET:?Set JVEDIO_ADMIN_SECRET}:/run/secrets/admin-password:ro'
```

STRM 远程索引默认拒绝未授权 origin：`JVEDIO_STRM_ALLOWED_ORIGINS` 填精确 HTTP(S) origin（不带路径）；访问内网服务还要填 `JVEDIO_STRM_ALLOWED_PRIVATE_ORIGINS`。

## 升级

> **⚠️ 从 12.0.0 升级到 12.1.x 的行为变更**：默认绑定地址由 `127.0.0.1` 改为 `0.0.0.0`，升级后局域网设备可直接访问。不想要这个暴露就加 `JVEDIO_BIND_ADDRESS=127.0.0.1`。`JVEDIO_CACHE_HOST_DIR` 已不再必填（缓存走镜像内匿名卷）；口令门改为在页面「设置 → 安全」开关，不再依赖 `JVEDIO_AUTH_MODE`。

1. 在页面「设置 → 关于 → 容器升级」检查版本、准备升级并下载备份；
2. 确认备份已保存到容器之外；
3. 改 env 里的 `JVEDIO_IMAGE` 为目标版本（如 `ghcr.io/spartawhy117/jvedionext:12.0.1`），然后：

```sh
docker compose --env-file jvedio.env -f compose.yaml pull
docker compose --env-file jvedio.env -f compose.yaml up -d
```

维护期间 `/health/ready` 返回 503，状态查询、登录、备份与取消维护仍可用。**数据被新版本初始化后旧镜像会拒绝打开**——不能靠改回旧标签继续用新数据，所以升级前的备份务必保存好。Docker 仓库不会主动推送新版本，每次都要主动 pull。

> **📌 用 digest 固定已验证版本**：把 `JVEDIO_IMAGE` 写成 `ghcr.io/spartawhy117/jvedionext@sha256:<digest>` 可锁定到字节级一致的确证产物，适合生产环境。候选 tag 会随构建变化，不能当作「自动发现的最新版本」。

> **ℹ️ 镜像可用性不会自动核实**：页面「容器升级」只校验版本号，不验证镜像是否真已发布。**桌面 Release 发布不等于 Docker 镜像已推送**——升级前先确认 `docker pull` 能拉到目标 tag。

## 灾备与恢复

### 两种数据包，用途不同

| 包类型 | 内容 | 适用场景 |
| --- | --- | --- |
| **用户数据包**（页面「导出用户数据」） | 数据库、设置、演员头像 | 换机器、迁移；**不含**认证配置与部署根 |
| **完整灾备包**（页面「下载备份」） | 上述内容 + 管理员凭据 + 部署根 + 密钥 | 灾难恢复、整机重建 |

普通迁移包会保留服务器管理员与部署根，但与含认证配置的完整灾备包用途不同——**恢复整机请用灾备包**。

### 恢复步骤

1. 停止失败的部署，保留原 `config` 目录、日志与原镜像；**不要覆盖现有数据库**。
2. 把可信的灾备 ZIP 解到隔离目录。
3. 用恢复脚本做校验并写入一个**尚不存在**的新目录：

```powershell
pwsh scripts/restore-server-backup.ps1 -BackupDirectory /absolute/path/extracted-backup -RestoreDirectory /absolute/path/new-restored-config
```

4. 脚本会校验 manifest、每项长度与 SHA256、以及两个数据库；拒绝已有目标目录、路径越界、链接、重复路径与损坏文件，**不删除旧目录**。
5. 用 manifest 记录的源镜像版本、恢复目录、独立缓存与测试端口启动隔离实例。
6. 核实登录、库 ID / 收藏、图片与播放均正常后，再切换到正式部署。

两条边界：

- 灾备包**包含认证与密钥**，应按敏感数据管理，不要随手分享或放进公开仓库。
- 数据库恢复**不能还原**媒体重命名或 sidecar 覆盖——媒体文件要另行备份。

## 反向代理与 STRM 补充

反向代理除转发普通 HTTP 流与 SSE，还要允许大文件上传与 `Range`：

- HTTPS 访问使用安全 Cookie；不要把服务器 origin 配成 `localhost` 后要求远端浏览器使用。
- STRM 的**重定向与 HLS 子资源同样受 origin 校验**——不因为初始地址获准就隐式放开全部网络。

## 常用配置参考

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `JVEDIO_IMAGE` | `jvedio:local` | 镜像名与标签；官方镜像填 `ghcr.io/spartawhy117/jvedionext:<版本>` |
| `JVEDIO_PORT` | `8080` | 宿主机映射端口 |
| `JVEDIO_BIND_ADDRESS` | `0.0.0.0` | 绑定地址即访问边界；要只允许本机就设 `127.0.0.1` |
| `JVEDIO_LAN_MODE` | `true` | 白名单留空时自动纳入本机网卡地址；`false` 则必须显式填白名单 |
| `JVEDIO_ALLOWED_HOSTS` | `localhost,127.0.0.1` | 允许的 Host 头 |
| `JVEDIO_MEDIA_DIR` | （必填） | 宿主机片源目录，挂到容器 `/media`；库的路径在页面建库时选择并写入后端，不在此配置 |
| `JVEDIO_CACHE_HOST_DIR` | 空（匿名卷） | 想把缓存落到宿主盘时才填，同时叠加 `-f compose.cache.yaml` |
| `JVEDIO_MEDIA_ACCESS` | `ro` | `ro` 只读；整理/删除需改 `rw` |
| `JVEDIO_METATUBE_SERVER_URL` | 空 | **抓取必填**，不填任务会直接失败 |
| `JVEDIO_STRM_ALLOWED_ORIGINS` | `[]` | STRM 允许的远端 origin |
| `JVEDIO_STRM_ALLOWED_PRIVATE_ORIGINS` | `[]` | 允许的内网 STRM origin |
| `JVEDIO_UID` / `JVEDIO_GID` | `1000` | 与宿主目录属主保持一致 |

## 排障

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 页面「数据加载失败」 | 本机代理劫持了 127.0.0.1 | 让代理放行本地回环 |
| 403 / Host 不匹配 | `JVEDIO_ALLOWED_HOSTS` 缺当前域名或 IP | 补上后重启容器 |
| 启动即失败 | `config` 不可写，或目录属主与 UID 不一致 | 修正属主，别用 root 跑 |
| 启动报 `No local host address resolved` | 容器内枚举不到本机网卡地址 | 显式填 `JVEDIO_ALLOWED_HOSTS` |
| 抓取全部失败 | 没配 MetaTube 地址 | 填设置或 `JVEDIO_METATUBE_SERVER_URL` |
| 有库无海报、不能播放 | `/media` 里没有对应片源 | 挂载片源，路径要与库记录一致 |
| 两个实例抢同一目录 | `config` 被重复挂载 | 一个数据目录只跑一个容器 |

日志在 `config/log/runtime/`。排障时保留 `config`、日志与原镜像，不要覆盖现有数据库，也不要用全局 `docker prune`。

---

开发与验证入口：`doc/developer.md`、`doc/testing/modules/docker-web.md`；宿主与恢复合同：`doc/modules/server/50-docker-server-host-and-security-design.md`、`doc/modules/updates/51-docker-update-backup-and-recovery-design.md`。
