# Yoshi for Claude

Yoshi is a personal finance app with cash, investing, and money movement in one place. This plugin lets you use your Yoshi account from Claude: ask about your accounts, spending, and investments, and prepare transfers, trades, checks, and automations in conversation.

## What you need

A Yoshi account. Sign up at [yoshi.ai](https://yoshi.ai/).

## What is in the plugin

- **The Yoshi connector.** A remote MCP server at `https://agents.yoshi.ai/mcp`. You sign in with your Yoshi account and choose what Claude can access. The plugin stores no credentials.
- **The Yoshi skill.** Instructions that tell Claude how to use the Yoshi tools and how to present the results: exact amounts, what the data covers, and the real state of any action.

## Setting it up

1. Add the plugin in Claude.
2. Connect the Yoshi connector that comes with it and sign in to Yoshi when asked. Adding the plugin does not connect your account for you.
3. Ask a question, such as "Show me my accounts and balances" or "Where did my money go last month?"

## How actions work

Claude never moves your money. When you ask for a transfer, a trade, a mailed check, or an automation, Yoshi prepares a request and gives you a link. Nothing happens until you open the Yoshi app, review the details, and approve with your passkey. You can ask Claude whether a request was approved and whether it went through.

## Automations and their limits

An automation is a standing instruction, such as a weekly transfer. You approve each one in the Yoshi app with your passkey, and you choose there whether it asks before each run or runs automatically.

An automation that runs automatically can move only what its approved terms allow. The approval screen shows the amount for each run, or the rule that calculates it, and any limit per run, day, week, or month. Yoshi applies those terms to every run.

The ceiling for each run is the amount you approved. For a fixed amount, that dollar amount is the ceiling. For a transfer or purchase whose amount is calculated when it runs, Yoshi requires a dollar maximum you choose before the automation can run automatically: a maximum per run, or a limit per day, week, or month. Every automation that runs automatically and calculates such an amount has one. A limit per day, week, or month that you approved caps the total across runs.

From Claude you can pause or resume an automation you already approved. Resuming restores the terms you approved. Claude cannot change an amount, a limit, or the run setting of an existing automation, and a new automation stays inactive until you approve it in the Yoshi app.

## Not financial advice

Nothing Claude says through this plugin is investment, tax, or legal advice. It is general information based on your Yoshi data and on market data. The plugin gives no personal recommendation to buy, sell, or hold a security, and Claude is told not to add one. The decision to trade is yours. Investments are not FDIC insured, are not deposits, and may lose value.

## Who provides the regulated services

Yoshi serves customers in the United States.

| Service | Provided by | Registration |
| --- | --- | --- |
| Securities products and brokerage services, including the trades you prepare here | Apex Clearing Corporation | SEC-registered broker-dealer, member of FINRA and SIPC. SEC number 8-23522, CRD number 13071. [FINRA BrokerCheck](https://www.finra.org/brokercheck) |
| Cash Account and banking services, including the transfers and mailed checks you prepare here | Column N.A., Member FDIC | National bank supervised by the Office of the Comptroller of the Currency. FDIC certificate number 58224 |

Yoshi is a financial technology company, not a bank.

## Privacy and support

- Privacy policy: https://yoshi.ai/privacypolicy/
- Terms of service: https://yoshi.ai/termsofservice/
- Support: https://yoshi.ai/support/
- Connector documentation: https://docs.yoshi.ai/guides/mcp
