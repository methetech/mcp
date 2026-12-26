# Export and import a repository ZIP in Inspect

> **Canonical Live Page:** https://methe.tech/help/gdp/export-and-import-repository-zip-safely/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/repository-zip-dosyalarini-guvenle-export-ve-import-etmek/](../../tr/help/help-zip-transfer.md)  
> **MCP `doc_id`:** `help-zip-transfer` · **Collection:** `help` · **Updated:** 2026-12-07

Native ZIP export filters repository contents. ZIP import writes files as it reads them, so an error can leave partial changes.

---

## Export from the intended repository

Select the intended repository in Inspect and choose Export ZIP. The native exporter includes tracked files and eligible untracked files. It respects configured ignore rules by default and excludes sensitive paths, Git metadata and unsafe links. Size limits can omit files.

Read the resulting file count and skipped-file information when available. Open the actual archive before sharing it; an export is not a full repository backup.

## Review the archive before opening it

Inspect the ZIP and its file paths before import. Preserve a recovery copy of existing destination files. Choose a practice repository when the archive's contents or overwrite scope is unclear.

The native importer applies path-fence and size checks, including rejection of traversal, absolute paths, symlink entries and protected targets. Its default bounds are 10,000 entries, 512 MiB total uncompressed data, 50 MiB per file and a compression-ratio limit of 100 for sufficiently large entries. Do not treat those checks as a guarantee that every entry was validated before any file was written.

## Import with Browse in the correct tab

In native Inspect, select the destination repository and use Browse to choose a ZIP. This can start import directly. The importer checks and writes entries sequentially; existing files can be overwritten. Read the reported result and inspect Uncommitted Changes.

## Check for files already written after an error

A later validation or filesystem error can leave earlier entries written or the current file partly written. The native ZIP import path does not create the pre-apply rollback snapshot used for ordinary patches. Inspect the current files before retrying and restore only what needs restoration from your separate recovery copy.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
