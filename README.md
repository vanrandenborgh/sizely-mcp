# Sizely MCP server

[Sizely](https://www.sizely.de/en/) finds ready-made furniture from many online shops that fits a measured space: a niche between two walls, or a free piece of wall. It also searches **rugs by size**: rugs, runners and doormats that fit a free floor area. You give the size in centimetres, Sizely returns only what really fits, with dimensions, price and a link to the shop.

This repository only describes the **remote MCP server** at `https://www.sizely.de/mcp` (Streamable HTTP). It is free and needs **no account and no API key**. Nothing to install or run locally. (Shops listed on Sizely can optionally send their own key to search only their products, see below.)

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
| `search_furniture_by_size` | Furniture that fits a niche (width + depth) or a wall (width), optional height, price, category, colour, country. With `type=floor`: rugs, runners and doormats for a floor area (`width` + `length`, optional `shape` round/rectangular/runner, `smaller_by` percent, `max_pile` mm) |
| `get_product` | All details of one match: dimensions, description, delivery time, price history, other colours and sizes |
| `find_similar` | Alternatives that fit the same space (other shops, colours, cheaper) |
| `plan_wall` | Several pieces that fill a wall or niche together (e.g. three shelves for 300 cm) |
| `create_search_alert` | Mail alert for new matches (furniture or rugs), double opt-in, no account |
| `create_price_alert` | One mail when a piece of furniture (or the same article in another shop) reaches a desired price; only for products whose price changes often (`price_alert` in `get_product`), double opt-in, no account |
| `list_categories`, `list_countries` | Valid categories and countries with product counts |

**Skirting boards:** `search_furniture_by_size`, `find_similar` (with a space of its own), `plan_wall` (board at the back) and `create_search_alert` take `skirting_depth` and `skirting_height` in cm. In a niche the board runs left, right and at the back, so furniture standing on the floor may be twice its depth narrower and once less deep; at a wall only the back counts. Furniture on feet at least as high as the board, and wall units, keep the whole space; each result then says `stands_over_skirting`.

The server also offers ready-made MCP prompts for each of these tasks (niche, wall, wall plan, similar furniture, search alert, price alert).

## Example prompts

- "Use Sizely to find a shelf for my niche: 40 cm wide, 30 cm deep, at most 180 cm high."
- "Find a sideboard for a 120 cm wall, white, under 300 euros."
- "Plan furniture for a 300 cm wall, 40 cm deep."
- "My niche is 80 × 35 cm and has a skirting board 6 cm high and 1.5 cm deep. What fits?"
- "Which rugs fit a free floor area of 200 × 300 cm in my living room?"
- "Find a round rug, 120 cm across, for under the dining table."
- "This sideboard is too expensive. Tell me by mail when it costs less than 200 euros."

## Countries

Germany, Austria, Switzerland, Spain, France, Italy, Netherlands, Portugal, Belgium and the United Kingdom (parameter `country`, default `de`).

## Shop API key (optional)

Shops listed on Sizely find a secret API key (`sk_…`) in their partner area. Sent as header `Authorization: Bearer sk_…`, it limits `search_furniture_by_size` (and the JSON search `/api/search`) to the shop's own products, with links straight to its product pages and its own rate limits, e.g. for a size search on the shop's own website or in its own assistant. The key covers only the search and does not belong in public code.

```json
{
  "mcpServers": {
    "my-shop-on-sizely": {
      "type": "http",
      "url": "https://www.sizely.de/mcp",
      "headers": { "Authorization": "Bearer sk_..." }
    }
  }
}
```

## Links

- Documentation: https://www.sizely.de/en/for-ai-assistants
- JSON API / OpenAPI: https://www.sizely.de/api/openapi.json
- llms.txt: https://www.sizely.de/llms.txt
- Contact: info@sizely.de
