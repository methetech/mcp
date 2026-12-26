# Kaktüs Doktoru — DOMAIN KNOWLEDGE · COMMERCE INFRASTRUCTURE

> **Canonical Live Page:** https://methe.tech/references/cactus-doctor/  
> **Turkish Version:** [https://methe.tech/referanslar/kaktus-doktoru/](../../tr/cases/case-kaktus-doktoru.md)  
> **MCP `doc_id`:** `case-kaktus-doktoru` · **Collection:** `cases` · **Updated:** 2026-12-26

My autonomous AI and edge-native database framework for Kaktüs Doktoru. 1,800 cactus species enriched dynamically via Vertex AI with 15-level taxonomy.

---

## Executive Summary & Key Pillars

Taxonomy, care guidance, product data, diagnostic logic, pricing, and stock all need to agree inside Kaktüs Doktoru. I treat botanical knowledge as operational data rather than content that sits beside the product catalog.

- **Outcome:** Species-aware product data connected to diagnostic guidance and curated inventory.
- **Key Capabilities:** Botanical Knowledge Graph · AI Diagnostic Flow · Integrated Commerce
## The Challenge

Kaktüs Doktoru required the creation of an encyclopedic plant dictionary covering approximately 1,800 cactus species and a comprehensive 15-level botanical taxonomy tree. Manually drafting and maintaining scientific content, species information, and care guidelines at this scale posed a severe operational burden that could take years.

At the same time, the platform needed to manage its e-commerce collections, containing more than 80 initial products, independently from the dictionary structure. It had to run with low latency on Cloudflare Edge and unify PayTR, Google Merchant Center, and Brevo integrations under a single architecture.

## The Execution (My Approach)

I built the core architecture of the platform on Astro SSR, Cloudflare D1, and Drizzle ORM. I paired this infrastructure with an autonomous content enrichment pipeline running Gemini 3.5 Flash via Vertex AI.

Using multi-threaded Python automations that I developed, encyclopedic content, care guidelines, and structured species data for approximately 1,801 cactus species in the database were automatically generated and enriched. To classify dictionary entries scientifically, a 15-level botanical taxonomy architecture was established.

I designed the commercial product catalog as a separate data and management layer from the encyclopedic dictionary. Catalog management for the 80+ initial products was automated with a cart system, PayTR payment infrastructure, and Google Merchant API integration. This allowed scientific content operations and sales operations to scale independently.

## The Impact (An Edge-Native Encyclopedia)

Today, Kaktüs Doktoru is an edge-native e-commerce and botanical information platform with over 85% of its operations—from content enrichment to product and sales management—driven by automation.

The dictionary content for approximately 1,800 cactus species and the 15-level taxonomy tree were made ready for deployment with minimal manual intervention, thanks to the developed AI and data processing pipeline. E-commerce collections with 80+ initial products and the encyclopedic botanical library were structured as two independent yet harmoniously working scalable layers within the same platform.

Live project: https://kaktusdoktoru.com
