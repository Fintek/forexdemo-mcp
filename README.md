# ForexDemo.com MCP server

Free Forex, gold and futures trading calculators and Forex demo account research at 59 brokers, for AI apps such as Claude and ChatGPT.

This repository only describes the hosted MCP server. There is nothing to install: your AI app connects to it over the internet.

**MCP server address:** `https://forexdemo.com/mcp`

- No sign-in, no API key, free.
- 19 read-only tools. They only work out figures or read research. They cannot trade, open accounts or see your accounts.
- Transport: Streamable HTTP. Official MCP Registry name: `com.forexdemo/forexdemo`.

Setup guide: https://forexdemo.com/ai-connector.html?utm_source=mcp&utm_medium=directory&utm_campaign=github

## Add it to your AI app

**Claude:** Customize, then Connectors, then Add custom connector. Name `ForexDemo.com`, address `https://forexdemo.com/mcp`, no sign-in.

**ChatGPT** (Business, Enterprise, Edu, and Pro for read-only tools): Plugins, then Add custom MCP server, with the same address.

**Apps that use a settings file** (Cursor, VS Code and others):

```json
{
  "mcpServers": {
    "forexdemo": {
      "url": "https://forexdemo.com/mcp"
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http forexdemo https://forexdemo.com/mcp
```

## Tools

**Calculators** (the same sums as the calculator pages on forexdemo.com):
`calculate_pip`, `calculate_position_size`, `calculate_profit`, `calculate_margin`, `calculate_compounding`, `calculate_drawdown`, `calculate_risk_reward`, `calculate_account_survival`, `calculate_kelly`, `calculate_win_rate`, `calculate_swap`, `calculate_yen_carry`, `calculate_slippage`, `calculate_futures`, `calculate_futures_contracts`

**Demo account research:** `find_demo_accounts`, `get_demo_account`

**Search:** `search`, `fetch`

## Example questions

- "What is one pip worth on 2 standard lots of EUR/USD in a USD account?"
- "I have a $5,000 account. How many lots of EUR/USD can I trade if I risk 1% with a 25-pip stop?"
- "How much margin do I need for 1 lot of USD/JPY at 30:1 leverage?"
- "Which brokers offer a MetaTrader 5 demo account with no time limit?"

## Try it and check its quality

[![ForexDemo.com MCP connector](https://glama.ai/mcp/connectors/com.forexdemo/forexdemo/badges/score.svg)](https://glama.ai/mcp/connectors/com.forexdemo/forexdemo)

Glama lists the server, scores its tools and lets you try them in your browser: https://glama.ai/mcp/connectors/com.forexdemo/forexdemo

## Privacy and support

No sign-in. ForexDemo.com does not store what you ask. Privacy policy: https://forexdemo.com/privacy.html#ai-apps

Questions or a wrong answer: forexdemonetwork@gmail.com

For education. Not financial advice.
