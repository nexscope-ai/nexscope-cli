# Complete tool catalog

The current source snapshot contains **777 MCP tools**. It preserves the
576-tool baseline and adds 159 Amazon Selling Partner API tools from the
deployed backend contract, plus 22 DataForSEO and GitHub tools and 19 trademark, design and social research entries. The research update also refreshes seven existing tools. The production call checks covered representative
REST and MCP operations. Discover current availability with your own connection.

Amazon Seller operations use a Nexscope API key and, where required, an owned
Seller Central connection. Successful calls cost 10 credits. Review preview
and confirmation requirements in the linked API documentation before writes.

WooCommerce has been bundled since 0.1.5. Version 0.1.6 also updates the bundled
eBay search schema. To check current server availability, refresh a separate
catalog with your existing production connection as shown below.

## Discover and validate offline

```sh
nexscope tools list
nexscope tools list --search tiktok
nexscope tools describe nexscope_amazon_search
nexscope tools call nexscope_amazon_search --input search.json --dry-run
```

`search.json` can contain `{"keyword":"desk lamp"}`. Examples are illustrative;
read the exact tool schema before using live data. Discovery and dry-run commands
use bundled resources and do not read credentials or connect to a server. Input
validation supports JSON Schema composition, required groups and nested values.
External schema references are refused. A compatibility adapter converts only
numeric schema bounds affected by the Java Long serializer; identifiers, enums
and input values are never converted.

## DataForSEO and GitHub repository search

```sh
nexscope tools list --search seo
nexscope tools describe nexscope_seo_bing_serp
nexscope tools call nexscope_seo_bing_serp keyword="desk lamp" --dry-run
nexscope tools describe social_github_repository_search
```

The 21 DataForSEO tools cover search results, business profiles and reviews,
domain technology and ownership, brand mentions, travel listings, and SERP AI
summaries. The server settles charges from the actual provider cost using the
configured pricing rules. Check `data.usage.billingStatus` and
`data.usage.chargedCredits` in the result. For a queued call, keep the
`data.callId` and look it up with `nexscope_seo_call_result`. This readback is
free. Reuse the original call ID when checking status.

GitHub Repository Search uses the public REST route
`POST /social/github/search/repositories` and the MCP tool
`social_github_repository_search`. A successful search costs 10 credits.

[Request and response examples](https://github.com/nexscope-ai/nexscope-ecommerce-api/commit/5b0da33f5ab040da2fe492a68bbfd3682ca72979).

## Chrome UX Report

```sh
nexscope tools list --search "chrome ux report"
nexscope tools describe nexscope_chrome_ux_report
nexscope tools call nexscope_chrome_ux_report url=https://www.allbirds.com/products/mens-wool-runner-nz-natural-black-blizzard --dry-run
```

The tool returns mobile p75 LCP, INP and CLS for a public page or its origin,
with inclusive dates for the 28-day window. Inspect level for URL or ORIGIN.
A result with measurements costs 10 credits. NO_DATA costs 0 when both lookups
have no sample. Attribute results to [Google Chrome UX Report](https://developer.chrome.com/docs/crux)
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The current source snapshot includes this tool. For a previously installed
binary, use tools refresh and select the refreshed catalog for discovery.
[Official MCP documentation](https://www.nexscope.ai/mcp-map/chrome-ux-report?co-from=githubCLI).

## WooCommerce public store data

The 11 WooCommerce tools cover products, product details, variations, categories,
tags, brands, attributes, attribute details, attribute terms, reviews and collection
statistics. They require `storeUrl` and any resource identifiers shown by `describe`.
A merchant secret is not required. Nexscope authentication still applies to live
execution. Each request costs 10 credits; failed requests are automatically refunded.

```sh
nexscope tools list --search woocommerce
nexscope tools describe nexscope_woocommerce_products
nexscope tools call nexscope_woocommerce_products storeUrl=https://cipherskincare.com pageSize=2 --dry-run
```

These commands use the updated source snapshot and do not execute a business
request. The server declares `readOnlyHint: false` for these paid tools; live calls
retain the CLI's explicit `--execute --allow-paid --allow-write` requirements.
No paid WooCommerce requests were made for this source synchronization.

For an already installed release, refresh a separate catalog instead of assuming
that pulling GitHub changes updated the installed binary:

```sh
nexscope tools refresh --out production-tools.json
nexscope tools list --catalog production-tools.json --search woocommerce
nexscope tools describe nexscope_woocommerce_products --catalog production-tools.json
nexscope tools call nexscope_woocommerce_products --catalog production-tools.json storeUrl=https://cipherskincare.com pageSize=2 --dry-run
```

Refresh uses the selected authenticated connection for discovery, not tool execution.

## Select an account and make one reviewed call

Use the existing browser connection or explicitly select `env-api-key` with
`NEXSCOPE_API_KEY` and `NEXSCOPE_PROXY_BASE`. Do not place keys in command arguments.
`--api-base` is a global browser-origin option before `tools`; omit it in env mode.

```sh
nexscope tools list --live
nexscope tools call nexscope_amazon_search --input search.json --execute --allow-paid --allow-write --out search-result
nexscope tools call nexscope_amazon_search --auth-mode env-api-key --input search.json --execute --allow-paid --allow-write --out key-search-result
```

Execute only after authorizing the real request and effects. The server does not
declare most paid tools read-only, so those tools also require `--allow-write`.
Inspect `annotations` and the operation's own preview/confirmation protocol;
this flag never synthesizes a preview, confirmation token or purchasing approval.

Before execution, the CLI reads the selected server's complete catalog again,
checks availability and validates the live input schema. It invokes exactly one
tool, with no retry, implicit page expansion or result cache. Generic tool cache
semantics are intentionally unspecified; the separately verified Amazon comparison
workflow retains its existing isolated session-success cache and request budget.

The new output directory contains the plan, redacted input, complete redacted
tool response, result and evidence manifest. Standard secret fields and the active
API key are removed from both structured results and duplicated JSON text. A tool
response has status `RESULT_READY`; this does not certify that an asynchronous job or host handoff has finished;
inspect its actual status and use the originating result-retrieval operation.
This adapter does not advertise client-side sampling, elicitation or host execution.
Such a server request returns `INTERACTION_REQUIRED`, rather than inventing an action.

## Refresh a snapshot explicitly

```sh
nexscope tools refresh --out current-tools.json
nexscope tools list --catalog current-tools.json
nexscope tools describe nexscope_amazon_search --catalog current-tools.json
```

Refresh performs metadata discovery only and requires the selected connection.
It writes a new file and cannot replace an existing snapshot. Runtime refresh
does not modify the installed package. Upstream schema changes need review;
catalog hashes detect corruption, not the identity of a party able to rewrite
the entire catalog. Only the selected, origin-bound server receives authentication.

## Verification scope

`tools describe` includes the versioned `api-contract.json` binding: exact MCP
name, schema hash, public endpoint and Skill identifier where the public docs
declare one. The two packaged comparison adapters additionally map their script
to the original research route. Missing public bindings remain unknown; the CLI
never guesses a REST path or claims to bundle every proprietary Skill instruction.

All 777 input schemas are checked, and all names/arguments are exercised through
the injected MCP transport. JSON/SSE framing, pagination, redirects, scope gates,
business errors, redaction and uncertain-result handling have regressions.
These catalog checks run offline. The previously recorded
real search `13007`, successful-search continuation and independent billing gates
remain explicitly unaccepted until verified separately.
