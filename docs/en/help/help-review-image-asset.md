# Submit and transform image assets with MCP

> **Canonical Live Page:** https://methe.tech/help/gdp/review-an-image-asset-change/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gorsel-asset-degisikligini-incelemek/](../../tr/help/help-review-image-asset.md)  
> **MCP `doc_id`:** `help-review-image-asset` · **Collection:** `help` · **Updated:** 2026-12-07

On a supported route, image tools stage a pending review item without changing the target repository file.

---

## Stage image review

The GDP MCP catalog exposes submit_image_asset for a PNG/JPEG repository source or supplied image data, target path, and intentional create or replace operation. transform_image_asset creates a deterministic, non-generative variant using crop, resize, rotate, flip, thumbnail, EXIF orientation normalization, background flattening, alpha adjustment, format conversion or compression. A visible descriptor is not proof that the selected route can execute it: the current Account Mode authority check reports compiler_implemented=false and execution_admissible=false for both tools.

## Inspect the validated preview

When an authorized execution route supports these tools, the result provides a preview and pending review item. Inspect the returned source, repository, target path, create/replace operation, dimensions, size and SHA-256. Do not assume a particular Desktop menu or panel exists in every installed build.

The source may be a safe PNG/JPEG repository path or supplied image data. Confirm the destination and overwrite intent before submitting.

## Apply or reject locally

Applying or rejecting a staged image is separate from the MCP call and requires a supported local review surface. The inspected native Store Shell source does not expose an Image Asset Review panel; if your installed build has no review action, leave the item pending. After a local apply, inspect the target and diff.

Do not retry these tools through the selected Account Mode route while its authority check reports execution_admissible=false. If a supported route or local review surface becomes available, verify it independently before applying or rejecting an item.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
