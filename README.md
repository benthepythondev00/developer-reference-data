# Developer Reference Data MCP: CVE, Certificates, Countries & 20 Tools

Twenty read-only developer tools and reference data for AI agents in one MCP server: UK grid carbon factors, cat breeds and facts, cdnjs libraries, Cert Spotter certificates, CIRCL CVE records and hash lookups, CISA KEV, ClickUp templates, ClinicalTrials.gov studies, CocoaPods specs, Codeberg repositories, and CountriesNow city lists for Germany or any country, dial codes, currencies, flags, population and US states. Hard 20-row cap, no source login or API key.

Ask an AI agent for a UK grid carbon factor, a certificate transparency record, the latest CISA KEV due dates, a CVE's affected products, a file hash's known identity, the npm-style JavaScript library details for cdnjs, a ClinicalTrials.gov study, a Codeberg repository, a CocoaPods index row, a ClickUp template, a city list for Germany or any country, a country's dial code, flag or currency, or a US state code, and get compact JSON rows from the live source. This is one MCP server with 20 read-only tools, each backed by its own Apify Actor. You need no Apify account, no login and no site API key for the Carbon Intensity API, CatFact, cdnjs, Cert Spotter, CIRCL Vulnerability Lookup, CIRCL Hashlookup, CISA KEV, ClickUp, ClinicalTrials.gov, CocoaPods, Codeberg or CountriesNow. The server is unofficial and not affiliated with those sources. **Tools**

- MCPize listing and API key: https://mcpize.com/mcp/developer-reference-data
- MCP endpoint: `https://developer-reference-data.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`, or keyless x402 pay-per-call at $0.01 USDC on Base per call
- Plans: Free $0 (50 calls/month); Pro $9/month (3,673 calls/month); Business $29/month (11,836 calls/month)
- Tools: 20 read-only tools; full live input schemas and examples in [tools.json](tools.json)
- Sample output: [examples/sample-output.json](examples/sample-output.json)
- Glama connector: https://glama.ai/mcp/connectors/io.github.benthepythondev00/developer-reference-data
- License: MIT (see [LICENSE](LICENSE)); last updated 2026-12-29
- Support: open an issue at https://github.com/benthepythondev00/developer-reference-data/issues or email benthepythondev0@gmail.com; privacy: https://mcpize.com/privacy; terms: https://mcpize.com/terms

## One-command client setup

### Claude Code

```bash
claude mcp add --transport http developer-reference-data https://developer-reference-data.mcpize.run/mcp --header "Authorization: Bearer YOUR_MCPIZE_API_KEY"
```

### Cursor

Copy `configs/cursor.mcp.json` into `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "developer-reference-data": {
      "url": "https://developer-reference-data.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCPIZE_API_KEY"
      }
    }
  }
}
```

### VS Code

Copy `configs/vscode.mcp.json` into `.vscode/mcp.json`:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "mcpize-api-key",
      "description": "MCPize API key for Developer Reference Data: CVE, Certificates, Countries & Packages (20 Tools)",
      "password": true
    }
  ],
  "servers": {
    "developer-reference-data": {
      "type": "http",
      "url": "https://developer-reference-data.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${input:mcpize-api-key}"
      }
    }
  }
}
```

### ChatGPT

In ChatGPT Settings -> Connectors -> Advanced -> Developer mode, create a connector with MCP server URL `https://developer-reference-data.mcpize.run/mcp` and the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header when custom headers are available. The Responses API object is in [configs/chatgpt-responses-api.json](configs/chatgpt-responses-api.json) and full steps are in [configs/chatgpt.md](configs/chatgpt.md).

## What can you ask?

- "Give me a random cat fact"
- "Get details for CVE-2021-44228"
- "Show me the 3 most recent CVE vulnerabilities"
- "Get the current UK National Grid carbon emission factors"
- "List some major cities in Canada"

## Tools

| Tool | What it returns |
|---|---|
| `get_cat_facts` | Get random cat facts with fact text and length from the CatFact API (2-15 s). |
| `get_cve_record` | Look up one CVE record from CIRCL Vulnerability Lookup with title, description, affected products and references (2-20 s). |
| `get_latest_cve_records` | Get the latest vulnerability records from CIRCL's CVE API with scores, aliases and affected versions (2-20 s). |
| `get_uk_carbon_factors` | Get UK National Grid electricity carbon emission factors in gCO2/kWh for 14 fuel types (2-15 s). |
| `list_canada_cities` | List city names from the CountriesNow countries endpoint's fixed Canada entry (2-15 s). |
| `list_cat_breeds` | List cat breeds with country, coat, origin and pattern from the CatFact API (2-15 s). |
| `list_cisa_kev_vulnerabilities` | List vulnerabilities in CISA's Known Exploited Vulnerabilities catalog with due dates and ransom flags (2-20 s). |
| `list_cocoapods_pods` | List rows from the CocoaPods all-pods version index CDN text file with prefix, shard and pod_name fields (2-15 s). |
| `list_country_cities` | List city names for Germany or any CountriesNow country, with offset paging (2-15 s). |
| `list_country_currencies` | List countries with ISO2, ISO3 and currency codes from CountriesNow (2-15 s). |
| `list_country_dial_codes` | List countries with ISO alpha-2 codes and international telephone dial codes from CountriesNow (2-15 s). |
| `list_country_flags` | List countries with ISO2/ISO3 codes and flag image URLs from CountriesNow (2-15 s). |
| `list_country_population` | List population rows from CountriesNow with country, code, ISO3, year and population value (2-15 s). |
| `list_us_states` | List US states and territories with full name and two-letter state code from CountriesNow (2-15 s). |
| `lookup_file_hash` | Look up a SHA-256 file hash in CIRCL Hashlookup for known file names, sizes, MIME types and malware labels (2-20 s). |
| `search_cdnjs_libraries` | Search cdnjs for JavaScript and CSS libraries or inspect one library by name (2-20 s). |
| `search_certspotter_certificates` | Search Cert Spotter certificate transparency issuances for a domain and its subdomains (2-20 s). |
| `search_clickup_templates` | List ClickUp workflow templates with title, item URL, creator byline and summary (5-30 s). |
| `search_clinical_trials` | Search ClinicalTrials.gov v2 for studies by condition, drug or term with status, phases, dates and locations (2-20 s). |
| `search_codeberg_repos` | Search public Codeberg repositories by keyword with owner, stars, forks, language and topics (5-40 s). |

Full input schemas, example arguments and example prompts for all 20 tools are in [tools.json](tools.json).

## Sample JSON output

`list_cisa_kev_vulnerabilities` (MCPize listing long description (https://mcpize.com/mcp/developer-reference-data), read 2026-12-29, 2026-12-18):

```json
{
  "cwes": [
    "CWE-78",
    "CWE-306"
  ],
  "cveid": "CVE-2026-151754",
  "notes": "https://trust.barracuda.com/security/cve-2026-151754 ; BOD 26-04: https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk ; Forensics Triage Requirements: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk ; https://nvd.nist.gov/vuln/detail/CVE-2026-151754",
  "duedate": "2026-12-20",
  "product": "Email Security Gateway (ESG)",
  "dateadded": "2026-12-17",
  "vendorproject": "Barracuda Networks",
  "requiredaction": "Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluat...",
  "vulnerabilityname": "Barracuda Email Security Gateway OS Command Injection Vulnerability",
  "knownransomwarecampaignuse": "Unknown",
  "source": "CISA KEV",
  "scraped_at": "2026-12-18T14:33:50.003602+00:00"
}
```

## Plans

| Plan | Price | Included calls |
|---|---|---|
| Free | $0 | 50 calls/month |
| Pro | $9/month | 3,673 calls/month |
| Business | $29/month | 11,836 calls/month |
| x402 | $0.01 USDC per call on Base | Keyless pay as you go |

## Links and limits

- [MCPize listing and API key](https://mcpize.com/mcp/developer-reference-data)
- [Glama connector](https://glama.ai/mcp/connectors/io.github.benthepythondev00/developer-reference-data)
- [Privacy policy](https://mcpize.com/privacy)
- [Terms](https://mcpize.com/terms)
- Every tool is read-only and returns JSON. Per-tool input fields and hard caps are declared in tools.json; the MCPize listing documents source coverage and limits.
- This repository is an independent companion for the hosted server at the MCPize endpoint above. It is not affiliated with or endorsed by the data sources the server reads.
