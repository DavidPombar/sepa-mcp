# SEPA MCP servers: ConversorSEPA and GenerateSEPA

[![GenerateSEPA MCP connector](https://glama.ai/mcp/connectors/com.generatesepa/sepa/badges/score.svg)](https://glama.ai/mcp/connectors/com.generatesepa/sepa)
[![ConversorSEPA MCP connector](https://glama.ai/mcp/connectors/es.conversorsepa/sepa/badges/score.svg)](https://glama.ai/mcp/connectors/es.conversorsepa/sepa)

Official remote [MCP](https://modelcontextprotocol.io) servers for SEPA payments, run by the team behind
[ConversorSEPA](https://www.conversorsepa.es) (Spanish) and [GenerateSEPA](https://www.generatesepa.com)
(English, German, French and Dutch). Your AI assistant can validate IBANs and SEPA files, and create SEPA XML
files ready to upload to your bank.

This repository only holds the public manifests (MCP Registry `server.json`, client configs). The servers are
hosted services: there is nothing to install or run.

| | ConversorSEPA | GenerateSEPA |
|---|---|---|
| Language | Spanish | English, German, French, Dutch |
| Free tools, no account | `https://www.conversorsepa.es/mcp` | `https://www.generatesepa.com/mcp` |
| Account tools, OAuth sign-in | `https://www.conversorsepa.es/mcp/account` | `https://www.generatesepa.com/mcp/account` |
| Guide | [Servidor MCP SEPA](https://www.conversorsepa.es/blog/servidor-mcp-sepa) | [SEPA MCP server](https://www.generatesepa.com/blog/sepa-mcp-server) |
| MCP Registry name | `es.conversorsepa/sepa` | `com.generatesepa/sepa` |

Transport: Streamable HTTP. Authentication: none for the free tools; OAuth 2.1 (dynamic client registration and
PKCE) on `/mcp/account`, or `Authorization: Bearer <API key>` from your account's Developers page.

## Tools

Free, no account:

| Tool | What it does |
|---|---|
| `validate_iban` | Validate up to 50 IBANs and return the bank and BIC of each |
| `generate_iban` | Calculate the IBAN of a Spanish account from its 20-digit CCC |
| `generate_random_iban` | Generate a structurally valid test IBAN for a SEPA country |
| `sepa_creditor_identifier` | Validate a SEPA creditor identifier, or generate one from the national ID |
| `validate_sepa_xml` | Validate a SEPA direct debit XML file (pain.008.001.02) and list its errors |
| `generate_girocode` | Generate a GiroCode (EPC QR code) for a SEPA credit transfer |
| `search_help` | Search the SEPA help center |

With your account:

| Tool | What it does |
|---|---|
| `create_transfer_file` | Create a SEPA credit transfer XML file (pain.001) |
| `create_direct_debit_file` | Create a SEPA direct debit XML file (pain.008) |
| `create_mandate`, `get_mandate`, `list_mandates` | Create and read SEPA direct debit mandates (PDF) |
| `get_account`, `list_profiles`, `list_conversions`, `get_subscription` | Read your account, creditor profiles, generated files and subscription |

## Connect

**Claude (web, desktop) and ChatGPT:** add a custom connector with the account URL of your brand, for example
`https://www.generatesepa.com/mcp/account`, and sign in when asked.

**Claude Code:**

```bash
claude mcp add --transport http generatesepa https://www.generatesepa.com/mcp/account
```

**Cursor, VS Code and other clients** that take a JSON config: see [`.mcp.json`](.mcp.json).

**Gemini CLI:**

```bash
gemini extensions install https://github.com/DavidPombar/sepa-mcp
```

## Files

- [`conversorsepa/server.json`](conversorsepa/server.json) and [`generatesepa/server.json`](generatesepa/server.json):
  entries in the [official MCP Registry](https://registry.modelcontextprotocol.io).
- [`.mcp.json`](.mcp.json): client configuration with both servers.
- [`gemini-extension.json`](gemini-extension.json): Gemini CLI extension (GenerateSEPA, free tools).

## Support

hola@conversorsepa.es · hello@generatesepa.com
