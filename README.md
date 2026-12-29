# FolioFlux

Cursor plugin that connects Cursor to FolioFlux (https://www.folioflux.com/?utm_source=cursor-marketplace&utm_medium=directory&utm_campaign=sprint1), a multi-currency finance workspace built on uploaded bank statements, through the hosted FolioFlux MCP server. It imports statements in 40 currencies and converts across 34.

Ask about cash flow, spending, income by client and runway. Every figure opens the source rows behind it and shows the exchange rate used. Access is read-only by default. Suggested changes need the workspace owner's approval in FolioFlux. FolioFlux never asks for bank logins and never moves money.

## Install

1. Open Cursor Settings, then Plugins.
2. Search for FolioFlux.
3. Click Install, then sign in to FolioFlux, choose one workspace you own and approve access for up to 30 days.

Manual setup and client notes: https://www.folioflux.com/mcp?utm_source=cursor-marketplace&utm_medium=directory&utm_campaign=sprint1

## MCP

The plugin's mcp.json points to the remote server:
https://www.folioflux.com/api/mcp (type: http)

Auth is OAuth. Each person signs in to FolioFlux and picks a workspace they own.

FolioFlux shows and explains finances. It gives no investment, tax, accounting or legal advice.
