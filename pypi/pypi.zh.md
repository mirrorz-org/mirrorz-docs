PyPI 镜像在每次同步成功后间隔 5 分钟同步一次。

### pip

#### 临时使用

```{ztmpl lang="bash"}
pip install -i {{endpoint}}/web/simple some-package
```

注意，`simple` 不能少。
pip 要求使用 `https` ，因此需要 `https` 而不是 `http`

#### 设为默认

升级 pip 到最新的版本后进行配置：

```{ztmpl lang="bash"}
python -m pip install --upgrade pip
pip config set global.index-url {{endpoint}}/web/simple
```

如果您到 pip 默认源的网络连接较差，临时使用本镜像站来升级 pip：

```{ztmpl lang="bash"}
python -m pip install -i {{endpoint}}/web/simple --upgrade pip
```

#### 配置多个镜像源

如果您想配置多个镜像源平衡负载，可在已经替换 `index-url` 的情况下通过以下方式继续增加源站：

```{ztmpl lang="bash"}
pip config set global.extra-index-url "<url1> <url2>..."
```

请自行替换引号内的内容，源地址之间需要有空格

例如

```{ztmpl lang="bash"}
pip config set global.extra-index-url "{{endpoint}}/web/simple"
```

### PDM

通过如下命令设置默认镜像：

```{ztmpl lang="bash"}
pdm config pypi.url {{endpoint}}/web/simple
```

### Poetry

通过以下命令为单个项目设置首选镜像：

```{ztmpl lang="bash"}
poetry source add --priority=primary mirrors {{endpoint}}/web/simple/
```

通过以下命令为单个项目设置补充镜像：

```{ztmpl lang="bash"}
poetry source add --priority=supplemental mirrors {{endpoint}}/web/simple/
```

Poetry 尚未支持全局设置镜像。参考 [issue 1632](https://github.com/python-poetry/poetry/issues/1632)。

使用全局镜像的临时方案是将 Poetry 的安装器切换回 pip，如下所示。但该方式会在将来的版本中停止支持，参考 [PR 7356](https://github.com/python-poetry/poetry/pull/7356)。

```{ztmpl lang="bash"}
poetry config experimental.new-installer false
```

### Astral uv

#### 临时使用 {#uv-temporary}

```{ztmpl lang="bash"}
uv pip install --default-index {{endpoint}}/web/simple some-package
```

#### 设为默认 {#uv-default}

如需为当前用户或整个系统配置镜像，请编辑以下位置的 `uv.toml`：

- Linux/Unix：`~/.config/uv/uv.toml` 或 `/etc/uv/uv.toml`
- Windows：`%AppData%\uv\uv.toml` 或 `%ProgramData%\uv\uv.toml`

如需仅为当前项目配置镜像，请编辑项目根目录下的 `uv.toml` 或 `pyproject.toml`。根据 uv 版本和配置文件选择以下一种写法。

##### uv 0.13.10 及以上版本

使用 [`proxy-index`](https://docs.astral.sh/uv/concepts/indexes/#proxy-indexes) 通过镜像查询和下载软件包，同时在 `uv.lock` 中保留 PyPI 的原始地址，方便与使用其他镜像或直接访问 PyPI 的用户共享锁文件。此功能目前处于预览阶段。

`uv.toml`：

```{ztmpl lang="toml"}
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

##### uv 0.13.10 之前的版本

将镜像设为默认索引，镜像地址会写入 `uv.lock`。

`uv.toml`：

```{ztmpl lang="toml"}
[[index]]
name = "mirror"
url = "{{endpoint}}/web/simple"
default = true
```

`pyproject.toml`：

```{ztmpl lang="toml"}
[[tool.uv.index]]
name = "mirror"
url = "{{endpoint}}/web/simple"
default = true
```

详情参考[官方配置文件文档](https://docs.astral.sh/uv/configuration/files/)。

## Homebrew

本节主要供 [Homebrew 帮助](../homebrew/)使用。

```{ztmpl lang="bash"}
export HOMEBREW_PIP_INDEX_URL="{{endpoint}}/web/simple"
```
