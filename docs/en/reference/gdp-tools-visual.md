# GDP Tools: VISUAL ASSETS & PAGE CAPTURE (9 Tools)

> **Canonical Live Page:** https://mcp.methe.tech/gdp#tools  
> **Turkish Version:** [https://mcp.methe.tech/tr/gdp#tools](../../tr/reference/gdp-tools-visual.md)  
> **MCP `doc_id`:** `gdp-tools-visual` · **Collection:** `reference` · **Updated:** 2026-12-26

9 GDP tools in VISUAL ASSETS & PAGE CAPTURE: list_images, inspect_image, read_image, read_images, read_image_region, compare_images, capture_page_image, transform_image_asset, submit_image_asset.

---

Complete reference, policy boundaries, inputs, outputs, and workflow roles for all **9 tools** in the **VISUAL ASSETS & PAGE CAPTURE** group of the GDP Tool Atlas.

## list_images

Lists repository image candidates filtered by extension, aspect ratio, or duplicate state without transferring raw image bytes.

- **Policy Boundary:** Read-only metadata inventory inside approved repository boundaries; never modifies or uploads visual files.
- **Inputs:** Optional: extensions, aspect_ratio, duplicate_only, include_tracked, include_ignored, cursor.
- **Outputs:** Paginated list of workspace image paths with lightweight metadata.
- **Workflow Role:** Discovers screenshots, icons, and UI assets before inspecting metadata or batch-reading selected images.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## inspect_image

Validates one repository PNG or JPEG and returns exact pixel dimensions, format, color metadata, and file hash without Base64 transfer.

- **Policy Boundary:** Read-only metadata inspection gated by GDP Desktop visual session enablement; blocks path traversal and sensitive locations.
- **Inputs:** Required: path. Optional: repo_id.
- **Outputs:** Width, height, byte length, format, alpha/color metadata, and SHA-256 digest.
- **Workflow Role:** Audits asset resolutions and aspect ratios cheaply before deciding which images need pixel inspection.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## read_image

Reads one safe repository PNG or JPEG and returns it as native typed image content for visual analysis.

- **Policy Boundary:** Read-only visual fetch requiring explicit GDP Desktop enablement; rejects absolute paths, symlinks, and internal state.
- **Inputs:** Required: path. Optional: repo_id.
- **Outputs:** Native typed image payload plus validated dimensions and hash metadata.
- **Workflow Role:** Lets AI clients visually inspect a screenshot, mockup, or icon directly from the local repository.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## read_images

Reads an ordered batch of up to 10 repository PNG or JPEG files in one all-or-nothing visual call.

- **Policy Boundary:** Read-only batch transfer enforcing aggregate byte, pixel, and duplicate-path safety caps under Desktop enablement.
- **Inputs:** Required: paths (1-10 unique repository-relative image paths). Optional: repo_id.
- **Outputs:** Ordered array of native image contents with per-image dimensions and digests.
- **Workflow Role:** Reviews multi-theme or multi-viewport screenshot sets in one turn instead of sequential calls.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## read_image_region

Returns one bounded raw-pixel crop from a repository PNG or JPEG for inspecting fine UI details without downscaling.

- **Policy Boundary:** Read-only crop; source image is never modified and EXIF orientation is not altered implicitly.
- **Inputs:** Required: path, x, y, width, height. Optional: output_width, output_height, repo_id.
- **Outputs:** Native PNG crop covering the exact requested bounding box.
- **Workflow Role:** Zooms into micro-typography, border alignment, or icon alignment defects on high-res captures.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## compare_images

Compares two repository PNG or JPEG images without implicit resizing and computes exact pixel and perceptual diff metrics.

- **Policy Boundary:** Deterministic read-only comparison; never modifies either image file.
- **Inputs:** Required: left_path, right_path. Optional: repo_id.
- **Outputs:** SHA-256 parity, dimension match, changed pixel ratio, alpha diff, MAE/RMSE, and perceptual similarity scores.
- **Workflow Role:** Proves visual regression safety objectively by comparing before-and-after UI screenshots.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## capture_page_image

Captures a clean PNG screenshot from an approved local loopback HTTP preview URL on the selected GDP Desktop.

- **Policy Boundary:** Restricted to approved loopback ports with a fresh isolated browser profile; cannot browse arbitrary external websites.
- **Inputs:** Required: url (loopback URL with explicit port). Optional: viewport_width, viewport_height, color_scheme, device_scale_factor, delay_ms, repo_id.
- **Outputs:** Native rendered PNG capture with viewport and color-scheme metadata.
- **Workflow Role:** Captures live local dev-server views across desktop, mobile, light, and dark modes for visual QA.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## transform_image_asset

Applies a deterministic non-generative image transform recipe (crop, resize, convert) and stages a GDP Desktop review item.

- **Policy Boundary:** Non-destructive staging only; repository files remain untouched until explicitly applied in GDP Desktop.
- **Inputs:** Required: source_path, operations, target_path. Optional: operation, overwrite, idempotency_key, repo_id.
- **Outputs:** Native preview image plus durable Image Asset Review item ID and output metadata.
- **Workflow Role:** Prepares optimized thumbnails, cropped screenshots, or resized assets with human-in-the-loop review.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)

## submit_image_asset

Validates and stages one image asset in private GDP state and creates a durable local review item for repository intake.

- **Policy Boundary:** Stages in isolated GDP state only; never overwrites or creates repository files without explicit GDP Desktop apply.
- **Inputs:** Required: target_path. Optional: data_base64, source_path, source_repo_id, overwrite, idempotency_key, source_metadata, repo_id.
- **Outputs:** Durable review item ID, validated image format/hash metadata, and target path status.
- **Workflow Role:** Safely hands off generated icons, diagrams, or media assets into local repository review.
- **How-to guide:** Inspect repository images and capture local previews (`help-visual-repository-inspection`)
