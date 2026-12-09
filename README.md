# image-uploader

English | [简体中文](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

PicGo Core-backed image upload CLI and MCP server. PicGo handles image hosting and uploaders; `image-uploader` provides a clean CLI, formatted output links (`url`, `markdown`, `html`, `bbcode`, `json`), and an MCP tool.

```mermaid
flowchart LR
    CLI["picgo-link CLI"] --> Core["PicGo Core CLI"]
    MCP["picgo-mcp MCP server"] --> Core
    Core --> Host["Configured PicGo Uploader"]
    CLI --> Links["URL / Markdown / HTML / BBCode"]
    MCP --> Links
```

## Requirements

- Python 3.10+
- [uv](https://docs.astral.sh/uv/)
- [PicGo Core](https://github.com/PicGo/PicGo-Core) with at least one configured uploader:

```powershell
npm install --global picgo
picgo set uploader
```

Credentials stay in PicGo's own local config. Set `PICGO_COMMAND` or pass `--picgo-command` if `picgo` is not on `PATH`.

## CLI Usage

```powershell
uv sync
uv run picgo-link .\figure.png
uv run picgo-link .\figure.png --format markdown --alt "Architecture diagram"
```

After publishing to PyPI:

```powershell
uvx --from picgo-mcp picgo-link .\figure.png --format markdown
```

## MCP Server

```json
{
  "mcpServers": {
    "picgo-mcp": {
      "command": "uvx",
      "args": ["picgo-mcp"]
    }
  }
}
```

Exposes `upload_image(file_path, alt_text?)` over `stdio` transport and returns `url`, `markdown`, `html`, and `bbcode`.

## License

[MIT](LICENSE)
