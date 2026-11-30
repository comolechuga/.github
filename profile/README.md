<p align="center">
  <img src="https://raw.githubusercontent.com/comolechuga/web/main/static/logo-128.png" alt="comolechuga logo" width="96">
</p>

# comolechuga

**comolechuga** is a small lettuce shop. You can:

- **search lettuce prices** by city and variety (on the website, without an account);
- **sign in** with Google or email and password;
- **place delivery orders** and see the quote (price × quantity + shipping)
  before confirming;
- **list your orders** and follow their status (pending → shipped → delivered).

The same shop works in two places: the website **https://comolechuga.cl** and
a **ChatGPT app**. Both channels share one account and the same orders. An
order placed from ChatGPT shows up on the website, and the reverse.

All data is invented. The shop exists to show, end to end, how an application
with an existing API and web frontend can expose the same capabilities to an
AI assistant, safely.

---

## What this demonstrates

| Capability | Website | ChatGPT | API docs (`/docs`) |
|---|---|---|---|
| Search prices | Public | Signed in | Public |
| List my orders | `orders:read` | Signed in | `orders:read` |
| Create an order | `orders:write` | Signed in | `orders:write` |

- **One API for every channel.** The website and the ChatGPT app call the same
  API, which validates OAuth tokens and enforces scopes and ownership itself.
  No client is trusted to filter data.
- **Standard sign-in in ChatGPT.** The MCP server requires an OAuth token for
  everything, with the MCP specification's challenges, so ChatGPT and any
  other MCP client sign in the same way. Searches from ChatGPT are recorded
  per user.
- **Try the API from its docs.** The generated Swagger UI signs in with the
  same accounts and calls the real API.
- **No token passthrough.** The MCP server exchanges the user's ChatGPT token
  for an API token through Auth0 On-Behalf-Of token exchange. The API can
  tell who acted and through which channel (`act` claim).
- **Only ChatGPT can reach the MCP server.** Mutual TLS with OpenAI-managed
  client certificates, checked at the load balancer and in the server.
- **Everything as code, deployed by CI.** Terraform and GitHub Actions with
  Workload Identity Federation (no keys). Each push to `main` deploys.

## Architecture

```
                         Auth0 (users, scopes, token exchange)
             ┌─────────────────────┴───────────────────────────────┐
  login+PKCE │                 login (ChatGPT)       On-Behalf-Of  │
             │                       │               exchange      │
Browser ──▶ web (SPA)                │                             │
             │ token for the API     │                             │
             ▼                       │                             │
        api.comolechuga.cl ◀─────────┼───── token for the API ─────┤
        prices · orders              │                             │
             ▲                                                     │
ChatGPT ══ mTLS ══▶ mcp.comolechuga.cl/mcp ── token for the MCP ───┘
```

Google Cloud: global load balancers, Cloud Run, Cloud Storage with CDN,
Firestore, Certificate Manager. Identity: Auth0. The API (FastAPI) and the
MCP server (FastMCP) are Python; the website is TypeScript (Svelte).

## Repositories

| Repository | What it is |
|---|---|
| [platform](https://github.com/comolechuga/platform) | Shared infrastructure: GCP base, CI identities, load balancers, DNS, Auth0 tenant. Also the contracts and design documents |
| [api](https://github.com/comolechuga/api) | Prices and orders API (FastAPI, Auth0 resource server) |
| [web](https://github.com/comolechuga/web) | Website at comolechuga.cl (Svelte SPA) |
| [mcp](https://github.com/comolechuga/mcp) | MCP server for ChatGPT (FastMCP) |

## Read next

0. [Architecture presentation](https://comolechuga.github.io/platform/)
   ([PDF](https://comolechuga.github.io/platform/comolechuga-architecture.pdf)):
   a 20-minute technical overview.
1. [Contracts](https://github.com/comolechuga/platform/blob/main/docs/contracts.md):
   the architecture, who owns what, the API and MCP contracts, CI and the Auth0 model.
2. [Design decisions](https://github.com/comolechuga/platform/blob/main/docs/decisions.md):
   the options considered, and why each was chosen.
3. [Verification](https://github.com/comolechuga/platform/blob/main/docs/verification.md):
   what was tested in production, with evidence, and what was not.
4. [Authentication in the MCP server](https://github.com/comolechuga/mcp/blob/main/docs/authentication.md):
   sign-in for the whole server and the On-Behalf-Of exchange.

## Try it

- Website: **https://comolechuga.cl**. Price search works without an account.
- ChatGPT: the app is not published in the ChatGPT directory. The MCP server
  only accepts connections from ChatGPT.
