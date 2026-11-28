# Installing the SEPA MCP server (for AI agents)

These are hosted remote servers. Do not clone, build or run anything: add a remote server entry to the MCP
settings and you are done.

1. Pick the brand by the user's language: ConversorSEPA for Spanish, GenerateSEPA for English, German, French or
   Dutch. If unsure, use GenerateSEPA.
2. Pick the URL:
   - Free tools only, no account: `https://www.generatesepa.com/mcp` (or `https://www.conversorsepa.es/mcp`).
   - With the user's account (create SEPA XML files and mandates): `https://www.generatesepa.com/mcp/account`
     (or `https://www.conversorsepa.es/mcp/account`). The client opens an OAuth 2.1 sign-in in the browser.
3. Add it to the MCP settings as a Streamable HTTP server. For Cline (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "generatesepa": {
      "type": "streamableHttp",
      "url": "https://www.generatesepa.com/mcp"
    }
  }
}
```

4. Check it works by calling `validate_iban` with `{"ibans": ["ES9121000418450200051332"]}`. It should return
   `valid: true` with the bank and BIC.

No environment variables, API keys or local dependencies are needed for the free tools. Instead of OAuth, an account
can also send `Authorization: Bearer <API key>` (Developers page of the account) to `/mcp`.
