# FAQ: Technical Details

> **Canonical Live Page:** https://methe.tech/faq/#technical  
> **Turkish Version:** [https://methe.tech/sss/#technical](../../tr/faq/faq-technical.md)  
> **MCP `doc_id`:** `faq-technical` · **Collection:** `faq` · **Updated:** 2026-12-26

11 answered questions about Technical Details.

---

## Which AI models do you use?

I use a provider-neutral architecture and choose models according to the workload, quality requirements, privacy constraints, latency, cost, licensing, and integration surface. Depending on the product or project, that can include OpenAI, Anthropic, Google, or suitable open models, including BYOK or local execution where supported.

## Do you depend on one model or cloud provider?

No. I prefer portable interfaces and provider-neutral control planes wherever practical. Cloudflare plays a central role in current edge and hosted GDP infrastructure, while model inference or heavier compute can run on other providers, local machines, private infrastructure, or dedicated compute pools whenever evidence shows they are the better fit.

## Can you train a custom model with my data?

Yes. Depending on the use case, I use RAG, fine-tuning, embeddings, retrieval pipelines, or local/private inference. Because the exact data path depends on the selected provider and deployment model, data exposure, retention, subprocessors, and isolation boundaries are documented explicitly for each implementation rather than assumed from a blanket promise.

## What are Agent systems and how are they used in projects?

Agent systems can plan, invoke tools, coordinate specialized workers, and recover from defined failure modes. I design autonomy around explicit authority, risk, observability, and evidence boundaries—so the level of human review depends on the action and deployment policy rather than running every workflow blindly.

## What infrastructure do projects run on?

Infrastructure is selected by workload. GDP is local-first for execution authority and uses Cloudflare for hosted edge control-plane functions. Other workloads run on local machines, private infrastructure, AWS, Azure, Google Cloud, or another compute provider when latency, cost, data locality, or operational requirements call for it.

## Do you prefer open-source or commercial solutions?

I evaluate open-source and commercial components by licensing, privacy, performance, portability, and long-term cost. Source availability, self-hosting rights, ownership, and third-party license obligations depend on the specific product, repository, and agreement and are stated explicitly up front.

## Where is my data stored and how is security ensured?

Security controls depend on the product and deployment path. I favor data minimization, encrypted transport, explicit access boundaries, short-lived credentials, scoped execution, and local or private deployment options where appropriate. Regulatory compliance and provider data-use terms are evaluated for the exact deployment, contract, and jurisdiction rather than treated as a blanket guarantee.

## Can I manage the project myself after delivery?

Digital independence is a core design goal. I prefer standard interfaces, exportability, local-first control, and self-hosted options wherever they fit. Source access, management rights, documentation, hosting choices, and support terms are clearly defined in the product or project agreement.

## What technologies do you use for web development projects?

For interactive web applications, I use React 19 and TypeScript, leveraging React Server Components (RSC), React Compiler optimizations, modern hooks like useOptimistic and useFormStatus, React Router v7, and Vite. For content-focused, editorial, and multi-language sites, I also use Astro with static-first delivery on Cloudflare Workers and Pages. Core Web Vitals, accessibility, and low-latency edge distribution are built in by default.

## Why do you prefer React 19 and modern frontend technologies?

React 19 remains one of the most mature, enterprise-supported frontend libraries for stateful interactive applications. Server Components reduce client JavaScript, React Compiler removes manual memoization boilerplate, TypeScript catches contract bugs early, and concurrent rendering keeps complex interfaces responsive—making it a reliable balance of speed and long-term maintainability when rich client state is genuinely needed.

## When do you use Astro and Cloudflare edge architecture instead of a full React SPA?

For public websites, product pages, documentation, blogs, and multi-language editorial surfaces—including methe.tech itself—I prefer Astro's static-first, zero-JavaScript-by-default architecture served through Cloudflare Workers and Pages with self-hosted fonts and clean edge caching. It delivers sub-second loads, near-zero layout shift, and clean HTML for search engines without shipping megabytes of unnecessary runtime JavaScript, while React islands or dedicated apps handle genuinely stateful workflows.
