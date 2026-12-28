# Immich 自托管照片/视频管理

一句话：高性能自托管照片与视频管理方案（Google Photos 的自建替代）：手机自动备份、网页/移动端浏览、人脸识别、CLIP 语义搜索，数据放在自己的服务器上。

官方仓库：https://github.com/immich-app/immich
官方文档：https://docs.immich.app/ （README 链接，安装指南在此）；主页 https://immich.app/
许可：GNU Affero General Public License v3.0（AGPL-3.0，GitHub 仓库页标注与 README 的 License: AGPLv3 徽章一致，2026-12-28 核查）。注意 AGPL 的网络使用条款：改了代码并对外提供服务须公开对应源码；自用部署不受影响。

## 什么时候用

- 想把手机照片/视频自动备份到自己服务器（NAS/VPS/家里小主机），不想数据进商业云。
- 家庭多用户共享相册、公开分享链接、伙伴共享（Partner Sharing）。
- 想要人脸识别聚类、按元数据/物体/人脸/CLIP 搜索、全球地图、回忆（x 年前的今天）等 Google Photos 式功能但自托管。
- 不适合：没有一台能长期开机的机器/存储（它要 Docker 常驻服务 + 大容量磁盘）；只想临时传文件（太重）；把 Immich 当唯一备份——官方 README 警告始终遵循 3-2-1 备份原则，它本身不是备份。

## 里面有什么 / 核心功能

README 功能表（移动端/网页端大多双端支持）要点：

- 上传与查看照片/视频；打开 App 自动备份、后台备份、选择性相册备份；资产去重。
- 下载到本地；多用户；相册与共享相册、公开分享、伙伴共享。
- RAW 格式支持；EXIF/地图元数据查看；按元数据、物体、人脸、CLIP 搜索。
- 人脸识别与聚类；回忆（Memories）；全球地图；归档与收藏；叠放照片（Stacked Photos）；标签（网页端）；文件夹视图；只读图库。
- LivePhoto/MotionPhoto 备份与播放；360 度图片显示（网页端）；用户自定义存储结构。
- OAuth 支持；API Keys（网页端）；管理员功能（用户管理，网页端）；离线支持（移动端）；可拖动滚动条、虚拟滚动。

仓库结构：`server/`、`web/`、`mobile/`（Flutter）、`machine-learning/`、`docker/`、`docs/`、`open-api/` 等；有简体中文 README 与界面翻译（README 列了多语言链接）。

官方 Demo：https://demo.immich.app （README 给了演示账号，移动端 Server Endpoint URL 填同一地址）；先试后装。

## 安装方式（照官方文档记录，需用户确认后才装，勿自行执行）

官方推荐 Docker Compose 部署。要求（官方文档 Requirements 页，2026-12-28 核查）：

- OS：推荐 Linux / *nix 64 位（Ubuntu、Debian 等）；非 Linux 的 Docker 体验差、官方强烈不推荐（Windows 用 Docker Desktop 或 WSL 2，macOS 用 Docker Desktop）。虚拟化跑完整 VM 没问题，LXC 里跑 Docker 不推荐。
- RAM：最低 6GB、推荐 8GB（4GB 只能关掉机器学习功能跑）；CPU：最低 2 核、推荐 4 核；支持 amd64 与 arm64（自 v3 起 amd64 的机器学习容器要求 x86-64-v2 指令集，约 2012 年后的 CPU 都支持；不支持的最后版本是 v2.7.5 且已停止支持）。
- 存储：推荐支持用户/组权限的 Unix 文件系统（EXT4、ZFS、APFS 等）；缩略图与转码视频平均让图库体积多 10-20%；Postgres 数据库文件通常 1-3GB，应放本地 SSD、绝不要放网络共享。
- 软件：Docker + Docker Compose 插件；命令必须是 `docker compose`（旧的 `docker-compose` 已弃用、Immich 不再支持）。

快速上手（官方文档 Quick start，照录步骤、未执行）：

```sh
mkdir ./immich-app
cd ./immich-app
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

然后改 `.env`：`UPLOAD_LOCATION`（上传文件存放处，选空间够的新目录）、`DB_DATA_LOCATION`（数据库存放处，不支持网络共享）、`DB_PASSWORD`（建议改随机密码，只用 A-Za-z0-9；Postgres 不对外暴露、仅本地认证）、`TZ`（取消注释改时区）、`IMMICH_VERSION`（可钉版本，如文档示例的 "v2.1.0" 写法）。启动：

```sh
docker compose up -d
```

以上只记录：下载文件、起容器、往用户机器/服务器装东西都须用户确认后才做，不自行执行；`.env` 里的数据库密码不要写进聊天或技能文件。

## 核心用法

1. 首次访问 `http://<machine-ip-address>:2283`，点 Getting Started 注册——第一个注册用户即管理员，管理员可再添加其他用户。
2. 网页端先传一张照片验证；移动端从 App Store / Google Play / GitHub Releases APK / FUTO F-Droid / Obtainium 下载（官方文档列的渠道），登录时 Server Endpoint URL 填 `http://<machine-ip-address>:2283`。
3. 手机备份：App 里点右上角云图标进备份页，选要备份的相册，拉到底点 Enable Backup；照片多时首次上传耗时长，可先选少量试（官方文档有选择性上传指南）；网页端 Job Queues 标签看处理进度。
4. 从 Google Photos 迁入：官方文档指路第三方工具 immich-go（配 Google Takeout）；已有照片档案可用 External Library 外部图库接入（官方文档有指南）。
5. 备份与恢复：Immich 有内置数据库备份（官方文档 database backup 页），但数据库只有元数据与用户信息——`UPLOAD_LOCATION` 里的照片/视频原件必须自己另做备份。

## 注意事项 / 限制

- 它是常驻服务不是一次性工具：要一台长期在线的机器、够大的磁盘和 6GB+ 内存；家里部署还要考虑外网访问方式（官方文档另有相关章节，本技能未展开，查文档）。
- 3-2-1 原则：Immich 不是备份本身，原件与数据库都要另有副本；升级前先备份（具体升级步骤查官方文档，不要凭记忆操作）。
- Windows 注意：Postgres 的 `DB_DATA_LOCATION` 必须在支持用户/组权限的文件系统上，NTFS/exFAT 不行，WSL 挂载宿主目录（`/mnt` 下）也不行；官方文档给了改用 Docker volume 的改法。
- 机器学习（人脸、CLIP 搜索）吃 CPU/内存，低配机器先关 ML 或预期变慢；amd64 旧 CPU 注意 x86-64-v2 要求。
- 管理员账号与 API Keys 是图库总钥匙：强密码、不要把 2283 端口裸奔公网（反代/HTTPS 做法查官方文档）。
- README 未展开的配置（环境变量全表、反向代理、硬件加速、升级/迁移）查 docs.immich.app，不要编造参数。
