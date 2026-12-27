# FreeAstroAPI Astrology for Claude

Use FreeAstroAPI's hosted MCP server from Claude Code. The plugin provides
Western, Vedic, and Chinese astrology calculations, forecasts, chart data, BaZi
chart images, and geocoding.

## Requirements

- A FreeAstroAPI account and API key
- Claude Code with plugin support

Create or copy an API key from the
[FreeAstroAPI dashboard](https://www.freeastroapi.com/dashboard), then export it
before starting Claude Code:

```bash
export FREEASTROAPI_API_KEY="your-api-key"
```

The key is read from your environment and sent only in the `X-API-Key` header to
`https://api.freeastroapi.com/mcp`. It is not stored in this repository.

## Install for local testing

```bash
git clone https://github.com/GabrielRw/freeastroapi-claude-plugin.git
export FREEASTROAPI_API_KEY="your-api-key"
claude --plugin-dir ./freeastroapi-claude-plugin
```

In Claude Code, run `/mcp` to confirm that `freeastroapi` is connected.

## Example requests

- Calculate a Western natal chart for a birth date, time, and location.
- Compare two people with a Vedic compatibility reading.
- Generate a BaZi chart and summarize the dominant elements.
- Draw a BaZi chart as an image, with labels in English, Simplified Chinese, or
  Traditional Chinese (`v1_chinese_bazi_chart`). If the birth time is unknown, say
  so and the hour pillar stays blank.
- Find the current transits for a natal chart.
- Look up coordinates for a city before calculating a chart.

## Links

- [MCP documentation](https://www.freeastroapi.com/docs/utilities/mcp)
- [API documentation](https://www.freeastroapi.com/docs)
- [Privacy policy](https://www.freeastroapi.com/privacy)
- [Terms of service](https://www.freeastroapi.com/terms)
- Support: support@freeastroapi.com
