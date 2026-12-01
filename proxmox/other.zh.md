### ISO 安装文件下载

```{ztmpl}
{{endpoint}}/iso/
```

### CT Templates

如果你需要加速 Proxmox 网页端下载 CT Templates，可以替换 CT Templates 的源。

具体方法：将 `/usr/share/perl5/PVE/APLInfo.pm` 文件中默认的源地址 `http://download.proxmox.com`
替换为

```{ztmpl}
{{endpoint}}
```


可以使用如下命令修改：

```{ztmpl lang="bash"}
cp /usr/share/perl5/PVE/APLInfo.pm /usr/share/perl5/PVE/APLInfo.pm_back
sed -i 's|http://download.proxmox.com|{{endpoint}}|g' /usr/share/perl5/PVE/APLInfo.pm
```

针对 `/usr/share/perl5/PVE/APLInfo.pm` 文件的修改，重启后生效。

## OpenMediaVault

本节供 [OpenMediaVault 帮助](../OpenMediaVault/)使用。

```{ztmpl lang="bash"}
omv-env set OMV_PROXMOX_APT_REPOSITORY_URL "{{endpoint}}/debian"
```
