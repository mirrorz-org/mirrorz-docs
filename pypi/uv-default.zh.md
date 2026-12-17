##### 将镜像设为默认索引

使用此配置时，uv 会将镜像地址写入 `uv.lock`。

`uv.toml`：

```{ztmpl lang="toml"}
[[index]]
url = "{{endpoint}}/web/simple"
default = true
```

`pyproject.toml`：

```{ztmpl lang="toml"}
[[tool.uv.index]]
url = "{{endpoint}}/web/simple"
default = true
```
