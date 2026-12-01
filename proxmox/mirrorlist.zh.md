### 自动选择 Proxmox 软件源镜像

APT 1.6 及以上版本可以使用 CERNET 的 mirrorlist。选择 Debian 版本和 Proxmox 服务后，将对应格式的配置写入该服务的源文件。APT 会按列表中的优先级选择镜像，下载失败时尝试下一个镜像。

#### 传统格式

```{ztmpl lang="properties" input="release service" path="/etc/apt/sources.list.d/proxmox.list"}
deb [signed-by={{keyring}}] mirror+{{scheme}}://mirrors.cernet.edu.cn/api/apt/mirrorlist/proxmox/debian/{{service}} {{release}} {{component}}
```

#### DEB822 格式

```{ztmpl lang="yaml" input="release service" path="/etc/apt/sources.list.d/proxmox.sources"}
Types: deb
URIs: mirror+{{scheme}}://mirrors.cernet.edu.cn/api/apt/mirrorlist/proxmox/debian/{{service}}
Suites: {{release}}
Components: {{component}}
Signed-By: {{keyring}}
```
