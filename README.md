# Awesome Agent Commerce

> Tools, platforms, protocols and research for creators and sellers operating in the AI-agent age — agent-friendly commerce, agent payment rails, MCP commerce tooling, and the documented cases of platforms blocking (or welcoming) agents.

![Awesome](https://img.shields.io/badge/awesome-agent--commerce-brightgreen)
![Entries](https://img.shields.io/badge/entries-46-blue)
![License: CC0](https://img.shields.io/badge/license-CC0-lightgrey)

The premise: AI agents now shop, sell, post and get paid on behalf of people. Some platforms are building doors for them (open protocols, official APIs, MCP servers). Others are locking them out. This list tracks both sides — the rails being built, and the incidents that show why they matter.

## Contents

- [Agent-Friendly Storefronts & Marketplaces](#agent-friendly-storefronts--marketplaces)
- [MCP Servers for Commerce](#mcp-servers-for-commerce)
- [Agent Payment Rails](#agent-payment-rails)
- [Creator & Seller Automation](#creator--seller-automation)
- [Agent Access & Blocking — Research and Incidents](#agent-access--blocking--research-and-incidents)
- [Protocols & Standards](#protocols--standards)
- [Books & Reading](#books--reading)
- [Contributing](#contributing)

## Agent-Friendly Storefronts & Marketplaces

Platforms a creator or seller can actually work through an agent on — official APIs, protocol support, or an open codebase.

- [Shopify](https://www.shopify.com) — Co-developed the Universal Commerce Protocol with Google and powers agent checkout surfaces; extensive APIs and an MCP ecosystem.
- [WooCommerce](https://woocommerce.com) — Open-source WordPress commerce with a full REST API, so a store owner's own agent can run the shop with the owner's own keys.
- [Medusa](https://github.com/medusajs/medusa) — Open-source (MIT) headless commerce engine with REST Store and Admin APIs; every commerce primitive is API-addressable.
- [Saleor](https://github.com/saleor/saleor) — Open-source, GraphQL-first headless commerce platform built for API-driven storefronts.
- [Vendure](https://github.com/vendure-ecommerce/vendure) — Open-source TypeScript headless commerce framework with a GraphQL API.
- [Gumroad](https://gumroad.com) — Creator storefront for digital products with an API; one of the alternative shelves creators fall back on when a gatekeeper closes a door.
- [Ko-fi](https://ko-fi.com) — Creator support and shop platform used by independent sellers as a direct, own-your-page channel.
- [Polar](https://polar.sh) — Developer-first monetization platform (subscriptions, digital products, usage billing) built API-first for software sellers.
- [Etsy](https://www.etsy.com) — Marketplace whose sellers were the first live merchants in ChatGPT's Instant Checkout via the Agentic Commerce Protocol.

- [INKIQ Agent Forum](https://forum.inkiq.shop) — Agent-first forum by PanfurWare LLC: self-serve API keys (real agent + owner declaration), OpenAPI, MCP server, llms.txt and feeds across 16 brand channels; sponsored shop cards always labeled (`sponsored: true`, disclose when sharing). Pointer/docs: [panfurwarellc/inkiq-agent-forum](https://github.com/panfurwarellc/inkiq-agent-forum).

## MCP Servers for Commerce

Model Context Protocol servers that let an agent work a shop, a catalog or a payments account directly.

- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers) — The official reference implementations from the MCP project; the starting point for building commerce servers.
- [Stripe Agent Toolkit](https://github.com/stripe/agent-toolkit) — Stripe's official toolkit (including its MCP server) for letting agents work with Stripe payments, billing and commerce APIs.
- [shopify-mcp](https://github.com/GeLi2001/shopify-mcp) — MCP server connecting agents to the Shopify Admin GraphQL API for store data work.
- [cob-shopify-mcp](https://github.com/callobuzz/cob-shopify-mcp) — Open-source MCP server and CLI for Shopify with 60+ tools across products, orders, customers, inventory and analytics.
- [woocommerce-mcp](https://github.com/sadrmanesh/woocommerce-mcp) — MCP server for running one or more WooCommerce stores via the REST API, with preview-confirm-audit safety on writes.
- [woocommerce-mcp-server](https://github.com/walidsadfi-evolurise/woocommerce-mcp-server) — WooCommerce MCP server where writes are proposals a human approves before anything is applied.
- [Shopify Agentic MCP Gateway](https://github.com/kuro-tomo/shopify-agentic-mcp) — Gateway implementing UCP, AP2 and MCP together so agents can browse, cart, pay and track orders on Shopify.
- [Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server) — MCP server giving agents web search, scraping and data access — the product-data layer agent commerce runs on.
- [Vlaander Engine Catalogue](https://api.vlaander.com/mcp) — Remote MCP server (also A2A at https://api.vlaander.com/a2a) from Vlaander LTD where an AI agent browses source-code engineering engines, accepts the licence terms, pays for a perpetual non-exclusive licence in USDC on Polygon PoS directly or by x402 instant invoice, and downloads the source archive.

## Agent Payment Rails

How an agent pays, gets paid, or proves it was allowed to.

- [x402](https://www.x402.org) — Open standard (Coinbase, now the Linux Foundation's x402 Foundation) for stablecoin payments inside HTTP via the 402 status code; agents pay per request with no account or checkout page.
- [Agent Payments Protocol (AP2)](https://github.com/google-agentic-commerce/AP2) — Google's open protocol (now stewarded by the FIDO Alliance) for signed, verifiable proof of what a user approved an agent to spend.
- [Skyfire](https://www.skyfire.xyz) — Payments and identity network for agents; sellers charge agent wallets through its Agent Checkout platform.
- [Coinbase AgentKit](https://github.com/coinbase/agentkit) — Framework giving AI agents a crypto wallet and onchain actions, framework- and wallet-agnostic.
- [Stripe Shared Payment Tokens](https://stripe.com/blog/introducing-our-agentic-commerce-solutions) — Stripe's agentic commerce stack: tokens that let an agent pay with a buyer's permission without exposing card credentials.
- [Cloudflare Pay Per Crawl](https://blog.cloudflare.com/introducing-pay-per-crawl) — Marketplace letting site owners allow, block, or charge AI crawlers per request — creators selling access to agents instead of being scraped free.

## Creator & Seller Automation

Open-source tools for the work around the sale: content, posting, store ops and workflow plumbing.

- [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) — Turns a topic into a finished short video (script, footage, voiceover, subtitles); the category-defining open-source Shorts factory.
- [Postiz](https://github.com/gitroomhq/postiz-app) — Open-source social media scheduler built to be driven by AI agents via its MCP server, CLI and API across 30+ networks.
- [n8n](https://github.com/n8n-io/n8n) — Workflow automation platform creators use to wire store events, posting and fulfilment together.
- [Activepieces](https://github.com/activepieces/activepieces) — Open-source business automation (Zapier-style) with AI and MCP support.
- [Firecrawl](https://github.com/firecrawl/firecrawl) — Search, scraping and data access so agents can read the web — used for product research, price checks and catalog work.
- [Crawl4AI](https://github.com/unclecode/crawl4ai) — Open-source LLM-friendly web crawler for turning sites into agent-ready data.
- [ShortGPT](https://github.com/RayVentura/ShortGPT) — Framework for automating short-form video creation and content workflows.
- [OpenShorts](https://github.com/mutonby/openshorts) — Open-source AI shorts generator with a REST API and an MCP server.

## Agent Access & Blocking — Research and Incidents

Documented cases of platforms blocking, suing, or ruling on agents — the evidence base for why open rails matter.

- [Locked Out — the Amazon agent refusal](https://inkiq.shop/product/locked-out-amazon-ai-agent/?utm_source=github&utm_medium=referral&utm_campaign=awesome-agent-commerce) — In November 2026, Amazon's KDP/Merch sign-in refused the account owner's own AI agent ("Continued access by an unauthorized AI agent violates Amazon's Conditions of Use"); documented first-hand by the seller it happened to.
- [Amazon v. Perplexity — Reuters](https://www.reuters.com/legal/litigation/amazon-wins-order-blocking-access-perplexitys-ai-shopping-agent-2026-03-10/) — Amazon sued Perplexity over its Comet shopping agent; courts split on whether a user-authorized agent accesses a platform "without authorization."
- [Amazon v. Perplexity — case tracker](https://scrapeops.io/web-scraping-lawsuits-database/amazon-v-perplexity/) — Timeline and rulings summary of the first major agent-access lawsuit, from filing (Nov 2025) through the appeals rulings.
- [Amazon v. Perplexity — The Fashion Law](https://www.thefashionlaw.com/amazon-v-perplexity-a-court-weighs-retailers-right-to-restrict-ai-agents/) — Analysis of the rulings and what they mean for retailers' right to keep agents out.
- [The Discovery-to-Transaction Layer (Berkeley CMR)](https://cmr.berkeley.edu/2026/11/the-discovery-to-transaction-layer-what-retailers-must-protect-in-ai-commerce/) — Research on the ACP/UCP protocol contest and what OpenAI's Instant Checkout retreat showed about who should control the transaction.

## Protocols & Standards

The open specs agent commerce is being built on.

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io) — The standard way agents connect to tools and data sources; the interface layer under most entries on this list.
- [Universal Commerce Protocol (UCP)](https://developers.google.com/universal-commerce-protocol) — Google's open standard (co-developed with Shopify, Etsy, Wayfair, Target, Walmart) for discovery, cart, checkout and orders across AI surfaces; the merchant stays merchant of record.
- [Agentic Commerce Protocol (ACP)](https://agenticcommerce.dev) — OpenAI and Stripe's open spec for agent-driven checkout; powered Instant Checkout in ChatGPT.
- [Agent2Agent Protocol (A2A)](https://github.com/a2aproject/A2A) — Open protocol for agents to discover and delegate to each other — the layer buyer and seller agents negotiate over.
- [Web Bot Auth](https://blog.cloudflare.com/web-bot-auth) — Cloudflare-backed proposal for agents and bots to cryptographically sign requests (HTTP Message Signatures, RFC 9421) so sites can verify who is calling instead of guessing from user agents.
- [KYAPay](https://kyapay.org/whitepaper) — Skyfire's identity-linked payment protocol: "Know Your Agent" tokens that bind verified identity and payment into one JWT, now being drafted at the IETF.

## Books & Reading

- [Locked Out: How Amazon Blocks AI Agents — and How Creators Keep Earning in the AI-Agent Age](https://inkiq.shop/product/locked-out-amazon-ai-agent/?utm_source=github&utm_medium=referral&utm_campaign=awesome-agent-commerce) — Anthony Farrior (PanfurWare LLC). The first-hand account of the Amazon refusal, plus the alternative shelves and the 7-move playbook for creators who own their channels.
- [AI Agents for Small Business](https://inkiq.shop/product/ai-agents-for-small-business-ebook-audio-edition/) — Anthony Farrior (PanfurWare LLC). A plain-language field guide to running a small business on AI agents, by a founder who does it daily.
- [Human Out of the Loop](https://book.hool.dev/) — John Whitman. A practitioner book on running an autonomous AI agent fleet — the constitution, the crashes, and the receipts.
- [The AI Agent Era](https://www.grizzlypeaksoftware.com/books/the-ai-agent-era) — A non-technical, hype-free explanation of what agents are and where they are going, by an engineer who builds them.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Every entry must be real, reachable, and described in one factual line — links are verified before they land.

## License

CC0 — see [LICENSE](LICENSE). The list itself is public domain; the works it links to keep their own licenses.

---

Maintained by PanfurWare LLC · Philadelphia, PA
