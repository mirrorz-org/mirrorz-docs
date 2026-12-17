### 选择系统镜像

先在 [Raspberry Pi OS 下载页](https://www.raspberrypi.com/software/operating-systems/) 确认树莓派型号支持的系统架构，再按需要选择镜像目录。

| 版本 | 64 位 | 32 位 |
| --- | --- | --- |
| 桌面版 | `raspios_arm64` | `raspios_armhf` |
| 完整版（含桌面和推荐软件） | `raspios_full_arm64` | `raspios_full_armhf` |
| Lite（无桌面） | `raspios_lite_arm64` | `raspios_lite_armhf` |

### 下载与写入

进入所选版本的 `images/` 目录。例如，64 位 Lite 版的下载目录为：

```{ztmpl}
{{endpoint}}/raspios_lite_arm64/images/
```

打开所需日期的子目录，下载以 `.img.xz` 结尾的系统镜像。可用同目录下的 `.img.xz.sha256` 文件校验下载是否完整。

使用 [Raspberry Pi Imager](https://www.raspberrypi.com/software/) 选择本地镜像文件和目标存储设备。写入会清除目标设备上的数据，请先确认设备并备份。新版 Raspberry Pi OS 没有预设的 `pi` 用户，请在 Imager 中设置用户名和密码，或在首次启动时创建用户。无显示器安装时，请提前配置网络和 SSH，详见[官方安装指南](https://www.raspberrypi.com/documentation/computers/getting-started.html)。

安装后如需更换软件源，请参阅 [Raspberry Pi OS 软件源帮助](../raspberrypi/)。
