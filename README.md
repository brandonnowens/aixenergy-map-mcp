# AIxEnergy Map MCP Server

AIxEnergy Map is a remote Model Context Protocol (MCP) server for data center siting, ISO/RTO interconnection and large-load queues, substations, transmission, utility tariffs, nodal power prices, and related grid and capital data. It gives AI assistants and scripts read-only access to AIxEnergy's project and grid datasets.

- Endpoint: `https://map.aixenergy.io/mcp` (Streamable HTTP)
- Transport: remote server, nothing to install locally
- Documentation: https://map.aixenergy.io/docs/mcp
- Website: https://map.aixenergy.io
- Membership: https://www.aixenergy.io/membership/
- Official MCP Registry name: `io.aixenergy/map`

This repository is the public home for the server's registry listing and usage documentation. The server itself is hosted by AIxEnergy, and its source code is not published here.

## Authentication

Clients can list the available tools without a token. Calling tools requires authentication.

Two options are supported:

1. **OAuth 2.1.** Point an OAuth-capable MCP client (Claude, ChatGPT, Cursor, VS Code, MCP Inspector) at `https://map.aixenergy.io/mcp`. The client opens a sign-in page; sign in with your `aixenergy.io` member account and approve read-only access. The server supports the authorization-code flow with PKCE, Dynamic Client Registration, and Client ID Metadata Documents.
   - Protected resource metadata: `https://map.aixenergy.io/.well-known/oauth-protected-resource`
   - Authorization server metadata: `https://map.aixenergy.io/.well-known/oauth-authorization-server`
2. **Bearer token.** Send `Authorization: Bearer <token>` with each request. Accepted tokens include OAuth access tokens, AIxEnergy member tokens, and personal API tokens (`aix_pat_...`) created after signing in at https://map.aixenergy.io/mcp. Scoped service keys are also supported.

Access depends on your AIxEnergy Intelligence plan. **AIxEnergy Data & MCP ($4,900/yr)** includes quarterly GIS/CSV Data Packs and 5,000 MCP tool calls per month. **Apps ($15,000/yr per seat)** and **Analyst ($25,000/yr per seat)** include full MCP. Current plan details are on the [membership page](https://www.aixenergy.io/membership/). Request a trial, live demo, or invoice at https://www.aixenergy.io/membership/#trial-request.

## Membership

MCP access is included with AIxEnergy Intelligence:

| Plan | Price | MCP access |
| --- | --- | --- |
| **AIxEnergy Data & MCP** | $4,900/yr | Quarterly GIS/CSV Data Packs and 5,000 MCP tool calls per month |
| **Apps** | $15,000/yr per seat | Full MCP included |
| **Analyst** | $25,000/yr per seat | Full MCP included |

Data & MCP is billed annually by card. Apps and Analyst start with a 7-day trial and are billed by invoice. Request a trial, live demo, or invoice at [https://www.aixenergy.io/membership/#trial-request](https://www.aixenergy.io/membership/#trial-request).

## Configuration

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your workspace, or to your user MCP configuration:

```json
{
  "servers": {
    "aixenergy-map": {
      "type": "http",
      "url": "https://map.aixenergy.io/mcp"
    }
  }
}
```

VS Code handles OAuth sign-in when the server asks for it. To use a bearer token instead, add a header:

```json
{
  "servers": {
    "aixenergy-map": {
      "type": "http",
      "url": "https://map.aixenergy.io/mcp",
      "headers": {
        "Authorization": "Bearer ${input:aixenergy-token}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "aixenergy-token",
      "description": "AIxEnergy MCP token",
      "password": true
    }
  ]
}
```

### Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "aixenergy-map": {
      "url": "https://map.aixenergy.io/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_AIXENERGY_MCP_TOKEN>"
      }
    }
  }
}
```

If you use OAuth instead, omit the `headers` block and sign in when Cursor prompts you.

### Claude

In Claude (desktop or web), open Settings, then Connectors, add a custom connector, and enter `https://map.aixenergy.io/mcp`. Complete the OAuth sign-in with your AIxEnergy account.

For Claude Desktop with a bearer token, you can also use `mcp-remote` in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "aixenergy-map": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@latest",
        "https://map.aixenergy.io/mcp",
        "--header",
        "Authorization: Bearer <YOUR_AIXENERGY_MCP_TOKEN>"
      ]
    }
  }
}
```

For Claude Code:

```bash
claude mcp add --transport http aixenergy-map https://map.aixenergy.io/mcp
```

### Direct HTTP example

```bash
curl -X POST https://map.aixenergy.io/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer <YOUR_AIXENERGY_MCP_TOKEN>" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_projects","arguments":{"query":"Northern Virginia"}}}'
```

## Tools

The server currently exposes 33 tools. Which tools and arguments you can call depends on your plan. The main groups:

**Projects and entities**
- `search_projects`: search data center projects, campuses, phases, and queue filings by text, location, developer, utility, ISO/RTO, status, or MW.
- `get_project_details`: full project dossier covering overview, siting and land, power and interconnection, energization ramp, load profile, behind-the-meter generation, electrical connection, and sources.
- `resolve_entity`: resolve project, organization, substation, or queue request names and aliases to canonical IDs.
- `semantic_search`: hybrid semantic and full-text search across AIxEnergy records.
- `profile_counterparty`: a company's data center portfolio, operating and planned MW, queue filings, and disclosed capital commitments.

**Interconnection and large-load queues**
- `underwrite_project_and_queue`: compare a project's announced claims with ISO/RTO queue filings, or search the queue.
- `search_dockets`: search public regulatory docket filings (for example PUCO, PUCT, NY DPS, FERC).

**Grid, substations, and power**
- `audit_substation_and_upgrades`: nearby high-voltage substations, transformer ratings, headroom, and estimated upgrade costs.
- `query_transmission_and_corridors`: high-voltage lines, corridor saturation, and regional growth forecasts.
- `evaluate_utility_and_tariffs`: serving utility, retail rates, large-load tariffs, and queue delay risk.
- `resolve_pnode_and_electrical_bus`: map a project or location to its nearest ISO/RTO pricing node and bus.
- `query_fuel_and_generation_assets`: gas pipelines, power plants, battery storage, and retired plant sites nearby.
- `generate_parametric_8760_profile`: modeled 8,760-hour load profile for a project or location.

**Site and regional screening**
- `assess_site_feasibility`: site viability, substation headroom, time-to-power, and fatal flaws.
- `screen_regional_capacity`: whether a market or area can support a target MW load.
- `query_area_intelligence_summary`: combined view of capacity, substations, transmission, gas, fiber, water, flood, and moratoria for an area.
- `audit_environmental_and_site_gates`: flood zones, wetlands, airspace limits, water stress, and hazard risks.
- `query_policy_zoning_and_pushback`: moratoria, zoning ordinances, review thresholds, and community opposition.
- `query_telecom_and_dark_fiber`: fiber routes, carrier diversity, and distance to internet exchange points.
- `compare_site_portfolio`: compare candidate sites against development criteria.
- `screen_equipment_demand`: screen projects in a territory for equipment supplier relevance.
- `benchmark_market_and_ecosystem`: wholesale price benchmarks, developer portfolios, and organizations.

**Composite analysis and reports**
- `underwrite_large_load_asset`: multi-domain underwriting report for a project or site.
- `simulate_grid_to_capital_shock`: how load, lead times, queue backlog, power prices, or interest rates affect energization and returns.
- `generate_executive_project_report`: executive dossier and Excel workbook for a project.
- `prepare_proposal_research`: structured proposal research background for a project or site.

**Database and workflows**
- `get_database_schema`, `get_dataset_coverage`, `execute_sql_query`: read-only schema, coverage, and SQL access for plans that include it.
- `list_site_monitors`, `manage_site_monitor`, `export_workflow_assessment`, `get_workflow_job`: customer site monitors and saved workflow exports.

## Data notes

- Missing values are left blank or null rather than filled with zero.
- Coordinates are approximate centroids for regional screening, not surveyed parcel boundaries.
- Modeled values, such as parametric load profiles, are labeled as modeled.

## Support

Questions or access requests: bowens@aixenergy.io

Trial, demo, or invoice: https://www.aixenergy.io/membership/#trial-request
