### Raspberry Pi OS 软件源

Raspberry Pi OS 同时使用基础软件仓库和 Raspberry Pi 专用仓库。本页介绍如何替换专用仓库。若要更换基础软件源，请先运行 `dpkg --print-architecture` 查看系统架构：

- `armhf`（32 位）请参考 [Raspbian 帮助](../raspbian/)。
- `arm64`（64 位）请参考 [Debian 帮助](../debian/)。

如需下载系统镜像，请参阅 [Raspberry Pi OS 镜像帮助](../raspberry-pi-os-images/)。

### 更换 Raspberry Pi 专用软件源

以下步骤适用于 32 位和 64 位系统。请先备份原文件，再根据系统中已有的文件选择一种方式。

#### DEB822 格式（Trixie 等）

编辑 `/etc/apt/sources.list.d/raspi.sources`，将指向 `archive.raspberrypi.com/debian/` 的 `URIs` 行替换为：

```{ztmpl lang="yaml"}
URIs: {{endpoint}}/
```

保留原有的 `Types`、`Suites`、`Components` 和 `Signed-By` 等字段。

#### 传统格式（Bookworm、Bullseye 等）

编辑 `/etc/apt/sources.list.d/raspi.list`，选择与当前系统对应的版本：

```{ztmpl lang="properties" input="release" path="/etc/apt/sources.list.d/raspi.list"}
deb {{endpoint}}/ {{release}} main
```

### 更新软件包索引

修改完成后，运行 `sudo apt update` 更新软件包索引。
