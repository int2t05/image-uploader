# image-uploader

[English](README.md) | 简体中文

[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

基于 PicGo Core 的图片上传 CLI 与 MCP server。PicGo 负责图床和上传；本项目负责命令行体验、链接格式和 MCP 工具。

~~~mermaid
flowchart LR
    CLI["picgo-link CLI"] --> Core["PicGo Core CLI"]
    MCP["picgo-mcp MCP server"] --> Core
    Core --> Host["PicGo 当前配置的图床"]
    CLI --> Links["URL / Markdown / HTML / BBCode"]
    MCP --> Links
~~~

## 环境

- Python 3.10+
- [uv](https://docs.astral.sh/uv/)
- [PicGo Core](https://github.com/PicGo/PicGo-Core)，并至少配置一个 uploader

安装 PicGo Core 并配置图床：

~~~powershell
npm install --global picgo
picgo set uploader
~~~

上传凭据保存在 PicGo 自己的本机配置中。本项目不读取或复制凭据；默认使用 PicGo 当前 uploader。若可执行文件不在 PATH，可设置 `PICGO_COMMAND` 或传入 `--picgo-command`。

## CLI

开发环境：

~~~powershell
uv sync
uv run picgo-link .\figure.png
uv run picgo-link .\figure.png --format markdown --alt "结构示意"
~~~

默认输出直链、Markdown、HTML 和 BBCode。`--format` 支持 `all`、`url`、`markdown`（简写 `md`）、`html`、`bbcode` 和 `json`。

发布到 PyPI 后，可以直接运行：

~~~powershell
uvx --from picgo-mcp picgo-link .\figure.png --format markdown
~~~

## MCP

本机开发运行：

~~~powershell
uv run picgo-mcp
~~~

MCP 使用 stdio transport，日志输出到 stderr。客户端配置示例（PyPI 发布后）：

~~~json
{
  "mcpServers": {
    "picgo-mcp": {
      "command": "uvx",
      "args": ["picgo-mcp"]
    }
  }
}
~~~

唯一工具 `upload_image(file_path, alt_text?)` 上传 MCP 主机可访问的本地文件，并返回 `url`、`markdown`、`html`、`bbcode`。文件路径必须对 MCP server 所在机器可见。

## 开发

~~~powershell
uv sync
uv run picgo-link --help
uv build
~~~

## License

[MIT](LICENSE)
