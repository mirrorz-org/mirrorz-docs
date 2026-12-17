### Astral uv

#### 临时使用 {#uv-temporary}

```{ztmpl lang="bash"}
uv pip install --default-index {{endpoint}}/web/simple some-package
```

#### 设为默认 {#uv-default}

请根据需要选择[配置文件](https://docs.astral.sh/uv/configuration/files/)：

- Linux/Unix：`~/.config/uv/uv.toml` 或 `/etc/uv/uv.toml`
- Windows：`%AppData%\uv\uv.toml` 或 `%ProgramData%\uv\uv.toml`
- 仅当前项目：项目根目录下的 `uv.toml` 或 `pyproject.toml`

从下方的[软件包索引配置](https://docs.astral.sh/uv/concepts/indexes/)中选择一种，按文件名使用对应的示例。
