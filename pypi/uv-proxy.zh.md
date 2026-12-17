##### 在 uv.lock 中保留 PyPI 地址（uv 0.13.10 及以上版本）

如果需要与使用其他镜像或直接访问 PyPI 的用户共享锁文件，可以使用 [`proxy-index`](https://docs.astral.sh/uv/concepts/indexes/#proxy-indexes) 通过镜像查询和下载软件包。此功能目前处于预览阶段。

`uv.toml`（请将 `preview-features` 放在文件开头）：

```{ztmpl lang="toml"}
preview-features = ["proxy-index"]

[[index]]
name = "pypi"
url = "https://pypi.org/simple"
default = true

[[proxy-index]]
name = "mirror"
url = "{{endpoint}}/web/simple"
artifact-base-url = "{{endpoint}}/web/packages"
proxy-for = "pypi"
```

`pyproject.toml`：

```{ztmpl lang="toml"}
[tool.uv]
preview-features = ["proxy-index"]

[[tool.uv.index]]
name = "pypi"
url = "https://pypi.org/simple"
default = true

[[tool.uv.proxy-index]]
name = "mirror"
url = "{{endpoint}}/web/simple"
artifact-base-url = "{{endpoint}}/web/packages"
proxy-for = "pypi"
```

如果 uv 提示 `` does not match the `artifact-base-url` prefix ``，说明索引中的软件包链接解析后的地址与配置的前缀不匹配。请检查镜像站和路径，或改用下方的默认索引配置。
