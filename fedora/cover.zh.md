## 收录范围

Fedora 官方会将不再受支持的 Fedora 版本的软件仓库从主镜像中移除，并转移至 archive 镜像中。故不受支持的 Fedora 版本无法使用所选择的镜像。请使用默认配置文件，以使 `yum` / `dnf` 自动获取可用的镜像源。

## 下载安装镜像

以 Fedora 45 的 x86_64 版本为例，根据安装方式和桌面环境选择目录：

```{ztmpl}
# 网络安装（安装时需要联网下载软件包）
{{endpoint}}/releases/45/Everything/x86_64/iso/

# Workstation（GNOME 桌面）
{{endpoint}}/releases/45/Workstation/x86_64/iso/

# KDE Plasma Desktop
{{endpoint}}/releases/45/KDE/x86_64/iso/

# Spins（Xfce、Cinnamon 等其他桌面环境）
{{endpoint}}/releases/45/Spins/x86_64/iso/
```

如需其他版本或架构，请从以下目录查找。各镜像站的收录范围可能有所不同。

```{ztmpl}
{{endpoint}}/releases/
```

下载所需的 `.iso` 文件和同目录下对应的 `CHECKSUM` 文件后，请按 [Fedora 官方指南](https://fedoraproject.org/security/) 验证签名和镜像校验和。
