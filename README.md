# Sizely MCP server

[Sizely](https://www.sizely.de/en/) finds ready-made furniture from many online shops that fits a measured space: a niche between two walls, or a free piece of wall. You give the size in centimetres, Sizely returns only furniture that really fits, with dimensions, price and a link to the shop.

This repository only describes the **remote MCP server** at `https://www.sizely.de/mcp` (Streamable HTTP). It is free and needs **no account and no API key**. Nothing to install or run locally.

## Install

**Grok Build (formerly Cursor):** one click on the button at [sizely.de/en/for-ai-assistants](https://www.sizely.de/en/for-ai-assistants#grok-build), or open this link (GitHub does not make it clickable):

```
cursor://anysphere.cursor-deeplink/mcp/install?name=sizely&config=eyJ1cmwiOiJodHRwczovL3d3dy5zaXplbHkuZGUvbWNwIn0%3D
```

**Any MCP client** (`mcp.json`, Claude Code, VS Code, Windsurf …):

```json
{
  "mcpServers": {
    "sizely": { "type": "http", "url": "https://www.sizely.de/mcp" }
  }
}
```

**ChatGPT:** [Sizely app in the ChatGPT store](https://chatgpt.com/plugins/plugin_asdk_app_6afc45c484dc8191a0e12c82561095f8) · **Claude:** [Sizely in the Claude directory](https://claude.ai/directory/sizely)

## Tools

| Tool | What it does |
|---|---|
| `search_furniture_by_size` | Furniture that fits a niche (width + depth) or a wall (width), optional height, price, category, colour, country |
| `get_product` | All details of one match: dimensions, description, delivery time, price history, other colours and sizes |
| `find_similar` | Alternatives that fit the same space (other shops, colours, cheaper) |
| `plan_wall` | Several pieces that fill a wall or niche together (e.g. three shelves for 300 cm) |
| `create_search_alert` | Mail alert for new matches, double opt-in, no account |
| `list_categories`, `list_countries` | Valid categories and countries with product counts |

## Example prompts

- "Use Sizely to find a shelf for my niche: 40 cm wide, 30 cm deep, at most 180 cm high."
- "Find a sideboard for a 120 cm wall, white, under 300 euros."
- "Plan furniture for a 300 cm wall, 40 cm deep."

## Countries

Germany, Austria, Switzerland, Spain, France, Italy, Netherlands, Portugal, Belgium and the United Kingdom (parameter `country`, default `de`).

## Links

- Documentation: https://www.sizely.de/en/for-ai-assistants
- JSON API / OpenAPI: https://www.sizely.de/api/openapi.json
- llms.txt: https://www.sizely.de/llms.txt
- Contact: info@sizely.de
