<img src="logo.png" width="96" alt="Sanzo Wada color stripes">

# Sanzo Wada Color Combinations: MCP server

A free remote MCP server that gives AI assistants all **348 color combinations and 159 colors** from Sanzo Wada's 1933 book *A Dictionary of Color Combinations* (配色総鑑), with HEX, RGB, CMYK, and the nearest NCS, RAL and paint matches.

- **Server address:** `https://sanzowada.art/mcp`
- **Transport:** Streamable HTTP
- **Account or API key:** not needed
- **Access:** read-only
- **MCP Registry name:** `art.sanzowada/colors`

This repository holds the documentation. The server itself is hosted at [sanzowada.art](https://sanzowada.art), so there is nothing to install or run.

## Connect

**Claude Code**

```bash
claude mcp add --transport http sanzo-wada https://sanzowada.art/mcp
```

**Claude (web and desktop):** open Settings, then Connectors, add a custom connector and paste `https://sanzowada.art/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "sanzo-wada": { "url": "https://sanzowada.art/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "sanzo-wada": { "type": "http", "url": "https://sanzowada.art/mcp" } } }
```

**Cline** (`cline_mcp_settings.json`)

```json
{ "mcpServers": { "sanzo-wada": { "type": "streamableHttp", "url": "https://sanzowada.art/mcp" } } }
```

## Tools

| Tool | What it does |
|---|---|
| `find_combinations` | Finds palettes by color group, exact color, number of colors, contrast, temperature or mood |
| `get_combination` | Returns one combination (1–348) with all codes, paint matches and a suggested role for each color in a room |
| `match_color` | Finds the closest Wada colors to a HEX code or a color name |
| `search_guides` | Searches short guides about rooms, outfits, design and the book |

Page links can be returned in 14 languages: en, es, pt, fr, de, it, nl, pl, tr, uk, ru, ja, ko, zh.

## Try asking

- Find a muted three-color palette with green and beige for my living room.
- What goes with #437742? Show Sanzo Wada palettes with HEX codes.
- Give me RAL and paint matches for Sanzo Wada combination 303.
- What should I wear with brown pants?

## Good to know

- HEX and RGB values are converted from the book's CMYK, so the screen shows an approximation of the printed color.
- Color groups, contrast levels and room roles are assigned by the website, not by the book.
- Paint matches are the nearest shades by calculation. Check a real sample before you paint.
- The server does not save the text of requests. It counts how often each tool is used per day. The web server keeps standard access logs.

## Links

- [Catalog of all 348 combinations](https://sanzowada.art/combos/)
- [All 159 colors](https://sanzowada.art/colors/)
- [Color guides](https://sanzowada.art/blog/)
- [Plain-text data for models](https://sanzowada.art/llms.txt)

## Credits

Color data: [dictionary-of-colour-combinations](https://github.com/mattdesl/dictionary-of-colour-combinations) by Matt DesLauriers (MIT). This project is not affiliated with Seigensha, the publisher of the modern edition.

## Guides in 14 languages

How-to articles about color for rooms, clothes and design: [guide index](https://2wzbvz894s-lang.github.io/sanzo-wada-mcp/).
