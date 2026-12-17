### Raspberry Pi OS 基础软件源

运行 `dpkg --print-architecture` 查看系统使用的软件包架构。即使运行的是 64 位内核，用户空间也可能是 32 位。

- `armhf`（32 位）使用 Raspbian 基础软件仓库，按下文配置。
- `arm64`（64 位）使用 Debian 基础软件仓库，请参考 [Debian 帮助](../debian/)。

两个架构还使用 [Raspberry Pi 专用软件仓库](../raspberrypi/)，需要单独配置。

### 更换 Raspbian 软件源

请先备份原文件，再根据系统中已有的文件选择一种方式。镜像地址末尾的 `/raspbian/raspbian/` 中，第一个 `raspbian` 是镜像目录名，第二个是 APT 仓库所在的子目录，两者都要保留。

#### DEB822 格式（Trixie 等）

编辑 `/etc/apt/sources.list.d/raspbian.sources`，将指向 Raspbian 仓库的 `URIs` 行替换为：

```{ztmpl lang="yaml"}
URIs: {{endpoint}}/raspbian/
```

保留原有的 `Architectures: armhf`、`Suites`、`Components` 和 `Signed-By` 等字段。

#### 传统格式（Bookworm、Bullseye 等）

编辑 `/etc/apt/sources.list`，选择与当前系统对应的版本。仅在原配置使用了 `multiarch` 仓库时启用相应选项。

```{ztmpl lang="properties" input="release src aarch64" path="/etc/apt/sources.list"}
deb {{endpoint}}/raspbian/ {{release}} main non-free contrib rpi
{{src}}deb-src {{endpoint}}/raspbian/ {{release}} main non-free contrib rpi
{{#multiarch}}
{{aarch64}}deb [arch=arm64] {{endpoint}}/multiarch/ {{release}} main
{{/multiarch}}
```

### 更新软件包索引

修改完成后，运行 `sudo apt update` 更新软件包索引。

### 相关链接

#### Raspbian 链接

*  Raspbian 主页：[https://www.raspbian.org](https://www.raspbian.org)
*  文档：[https://www.raspbian.org/RaspbianDocumentation](https://www.raspbian.org/RaspbianDocumentation)
*  Bug 反馈：[https://www.raspbian.org/RaspbianBugs](https://www.raspbian.org/RaspbianBugs)
*  镜像列表: [https://www.raspbian.org/RaspbianMirrors](https://www.raspbian.org/RaspbianMirrors)

#### 树莓派链接

* 树莓派基金会主页：[https://www.raspberrypi.org/](https://www.raspberrypi.org/)
* 树莓派基金会论坛 Raspberry Pi OS 版块：[https://raspberrypi.org/forums/viewforum.php?f=66](https://raspberrypi.org/forums/viewforum.php?f=66)

### 关于本文档

本文档内容的原始版本由 Raspberry Pi 中文社区“树莓爱好者论坛”提供。按照 [知识共享署名 - 非商业性使用 3.0 中国大陆许可协议](http://creativecommons.org/licenses/by-nc/3.0/cn/) 授权清华大学镜像站使用。

TUNA 提供的修改版本同样使用 [知识共享署名 - 非商业性使用 3.0 中国大陆许可协议](http://creativecommons.org/licenses/by-nc/3.0/cn/)。
