# Inspect repository images and capture local previews

> **Canonical Live Page:** https://methe.tech/help/gdp/inspect-images-and-local-preview-pages/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gorselleri-ve-yerel-onizleme-sayfalarini-inceleme/](../../tr/help/help-visual-repository-inspection.md)  
> **MCP `doc_id`:** `help-visual-repository-inspection` · **Collection:** `help` · **Updated:** 2026-12-28

Choose metadata, image batches, crops or deterministic comparisons; capture approved loopback previews without assuming deployment.

---

## Discover and inspect workspace images

`list_images` returns a bounded cursor-paginated, content-free inventory with Git state, validation, dimensions, hashes and duplicate groups. Filter by prefix, dimensions or state as needed. `inspect_image` returns metadata without image bytes or Base64. On an explicitly enabled route, safe repository-relative PNG/JPEG paths may include untracked or ignored files; absolute paths, traversal, symlinks, GDP internal state and sensitive locations are rejected.

## Read, crop and compare

`read_image` returns native image content. For multiple images use `read_images` (ordered batch of up to ten, all-or-nothing, no duplicate normalized paths and aggregate limits). `read_image_region` returns a bounded raw-pixel crop as PNG without modifying the source or implicitly applying EXIF orientation. `compare_images` reports deterministic hash, dimensions, pixel/alpha, MAE/RMSE and perceptual metrics with no implicit resize. A matching hash, size or score is not by itself a design-quality assessment.

## Capture and review a local preview

Start an approved preview service and wait for actual readiness. `capture_page_image` accepts loopback HTTP with an explicit approved port, no query or fragment; set viewport, scale, bounded settle delay and light/dark scheme. Its PNG is limited to 700 KB. It does not capture arbitrary external sites or establish public deployment.

The separate `transform_image_asset` and `submit_image_asset` contracts stage review items rather than editing repository files. On the inspected account-node route these two descriptors were visible but execution was not admissible. Verify your live route and review surface; never promise apply from a catalog entry. Inspect sensitive content before sharing screenshots or image bytes.

> **Surface:** `cross-surface` · **Category:** `how-to` · **Source Reviewed:** 2026-12-28
