### Proxmox 软件源

#### 传统格式（`/etc/apt/sources.list.d/pve-no-subscription.list`）：

新建 `/etc/apt/sources.list.d/pve-no-subscription.list`（如果选择的不是 pve，需要使用另一个文件名），内容为：

```{ztmpl lang="properties" input="release service" path="/etc/apt/sources.list.d/pve-no-subscription.list"}
deb {{endpoint}}/debian/{{service}} {{release}} {{component}}
```

#### DEB822 格式（`/etc/apt/sources.list.d/pve-no-subscription.sources`）：

```{ztmpl lang="yaml" input="release service" path="/etc/apt/sources.list.d/pve-no-subscription.sources"}
Types: deb
URIs: {{endpoint}}/debian/{{service}}
Suites: {{release}}
Components: {{component}}
Signed-By: {{keyring}}
```

注意快速配置中的文件名需要根据需求而修改。
