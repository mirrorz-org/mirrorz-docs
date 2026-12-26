ROS 2 官方目前通过 `ros2-apt-source` 软件包管理软件仓库配置和签名密钥。以下方法使用 ROS 官方提供的初始密钥验证镜像站的软件包，并通过 APT 安装 `ros2-apt-source`。后续密钥更新由软件包管理。

## 配置镜像源

### 获取 ROS 官方签名密钥

如果已安装 ros2-apt-source，可跳过本节。

安装所需工具：

```{ztmpl lang="bash"}
{{sudo}}apt update && {{sudo}}apt install ca-certificates curl
```

下载 ROS 官方签名密钥：

```{ztmpl lang="bash"}
curl -fsSL https://raw.githubusercontent.com/ros-infrastructure/ros-apt-source/main/ros-apt-source/keys/ros2-archive-keyring.gpg | {{sudo}}tee /usr/share/keyrings/ros2-archive-keyring.gpg > /dev/null
{{sudo}}chmod a+r /usr/share/keyrings/ros2-archive-keyring.gpg
```

### 添加镜像站软件源

请选择与当前系统对应的发行版，然后执行以下命令：

```{ztmpl lang="bash" input="release"}
printf '%s\n' \
    'Types: deb' \
    'URIs: {{endpoint}}/ubuntu' \
    'Suites: {{release}}' \
    'Components: main' \
    'Architectures-Remove: i386' \
    'Signed-By: /usr/share/keyrings/ros2-archive-keyring.gpg' \
    | {{sudo}}tee /etc/apt/sources.list.d/ros2-mirror.sources > /dev/null
```

镜像站暂未同步 i386 架构的软件包，因此排除该架构。

### 安装官方软件源和密钥管理包

`ros2-apt-source` 软件包会自动维护 ROS 签名密钥及默认的软件源配置。安装前使用 `dpkg-divert` 禁用默认软件源，以免软件包更新后重新启用官方源。

```{ztmpl lang="bash"}
{{sudo}}dpkg-divert --local --rename --add --divert /etc/apt/sources.list.d/ros2.sources.disabled /etc/apt/sources.list.d/ros2.sources
{{sudo}}apt update && {{sudo}}apt install ros2-apt-source
```

配置完成后，ROS 软件包将通过镜像站获取，签名密钥由 `ros2-apt-source` 自动更新。
后续安装请参考下方的官方文档。

## 恢复官方软件源

如需恢复官方软件源，可执行：

```{ztmpl lang="bash"}
{{sudo}}rm /etc/apt/sources.list.d/ros2-mirror.sources
{{sudo}}dpkg-divert --local --rename --remove --divert /etc/apt/sources.list.d/ros2.sources.disabled /etc/apt/sources.list.d/ros2.sources
{{sudo}}apt update
```

### 参考

- [ROS 2 Lyrical 安装说明](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html)
- [ROS 2 Jazzy 安装说明](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- [ROS 2 Humble 安装说明](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [ros-apt-source](https://github.com/ros-infrastructure/ros-apt-source)
- [ROS signing key migration guide](https://discourse.openrobotics.org/t/ros-signing-key-migration-guide/43937)

### rosdep

参考 [ROS Distro 帮助](../rosdistro/)
