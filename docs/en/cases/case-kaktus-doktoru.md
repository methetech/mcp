# Kaktüs Doktoru — DOMAIN KNOWLEDGE · COMMERCE INFRASTRUCTURE

> **Canonical Live Page:** https://methe.tech/references/cactus-doctor/  
> **Turkish Version:** [https://methe.tech/referanslar/kaktus-doktoru/](../../tr/cases/case-kaktus-doktoru.md)  
> **MCP `doc_id`:** `case-kaktus-doktoru` · **Collection:** `cases` · **Updated:** 2026-12-28

Botanical knowledge and commerce architecture: localized taxonomy, dictionary, catalog, stock and checkout workflows.

---

## Executive Summary & Key Pillars

Botanical taxonomy and dictionary records linked to localized catalog, variants and stock flows.

- **Outcome:** Linked botanical and catalog data with commerce workflow code.
- **Project scope:** Botanical Taxonomy · Product–Dictionary Links · Commerce Workflow

## The Challenge

Kaktüs Doktoru brings botanical knowledge and retail together. Its project scope calls for a plant dictionary and hierarchical taxonomy connected to the products people can actually find and purchase, rather than a detached content library.

## The Architecture

The source reviewed on December 28, 2026 defines taxonomy and botanical dictionary records, localized content, product-to-dictionary links, product variants and stock. The storefront and search/dictionary data are built from these linked concepts. Commerce code includes order-stock reservation and a PayTR payment adapter; merchant-feed code prepares and validates Google and Microsoft catalog projections.

## Evidence and limits

This describes implemented source paths, not a live provider or checkout test. Earlier project narratives described large catalog and species-count goals; current record counts, scientific accuracy, production synchronization, payment activation and latency are not established by this source review. The project link is a reference, not proof that every workflow is operating in production.

Project link (not runtime evidence): https://kaktusdoktoru.com
