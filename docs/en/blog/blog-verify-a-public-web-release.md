# How to verify a public web release

> **Canonical Live Page:** https://methe.tech/blog/verify-a-public-web-release/  
> **Turkish Version:** [https://methe.tech/blogum/web-yayinini-dogrulama/](../../tr/blog/blog-verify-a-public-web-release.md)  
> **MCP `doc_id`:** `blog-verify-a-public-web-release` · **Collection:** `blog` · **Updated:** 2026-12-28

Use the source revision, deployment identity and a public readback to verify what visitors receive after a web release.

---

## Local evidence and public release

A local Git revision, passing check or GDP checkpoint alone does not establish a public release. Deployment authority is a separate step. Match the deployment ID to an independent public URL readback; if no live result exists, report local verification only.

## Record the source, deployment and public result

Save the Git revision that contains the approved change and the deployment ID that built it. Then request the public URL a visitor uses. Record the returned status, canonical URL and a visible change you can recognize in the response. If the release adds an article, use its exact title and part of its opening paragraph.

Check each affected hostname through its own public URL. A deployment can be active while a custom domain still serves its previous document during propagation. Keep the release pending while those observations disagree.

## Check links and assets as visitors use them

For a bilingual article, open both URLs. Each page should name itself as canonical and point back to its counterpart with the correct language code. Check the sitemap once both URLs return the expected document. Request an unknown slug in the same family and verify that it returns 404. Follow one historical link and check its exact redirect target, including any query parameters that should survive.

Open a tab before the release and keep it open while checking the new page in a fresh tab. In the old tab, load a part of the interface that fetches a stylesheet or module on demand. Its old hashed asset should still come back with the expected content type. Then open the new page in a browser profile that already has the site's service worker installed. These two checks cover different ways visitors can cross a deployment boundary.

## Make the verification useful during rollback

Keep the approved source revision, active deployment ID, public URLs and expected results together. Save the evidence before changing anything if a check fails. Record which document changed, which asset failed and which hostname showed the problem. When restoring the presentation, run the same checks on the restored page and both asset generations.

If you intentionally skip a deployment, check which changes the next release will include. A later push builds from its complete source tree, so it can carry an earlier held change along with the new one. Keep unfinished work out of the production branch, or use a build gate that stays active until the change is ready.

For production checks near booking, billing or authentication, use read-only requests for public behavior. Exercise flows that write data in an isolated environment with synthetic sessions and controlled providers.
