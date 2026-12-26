# Manage Global Allowed and Blocked Commands in GDP Desktop

> **Canonical Live Page:** https://methe.tech/help/gdp/manage-allowed-and-blocked-commands/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/izin-verilen-ve-engellenen-komutlari-yonetmek/](../../tr/help/help-desktop-command-rules.md)  
> **MCP `doc_id`:** `help-desktop-command-rules` · **Collection:** `help` · **Updated:** 2026-12-07

Allowed and Blocked Commands apply across repositories in one GDP Desktop installation; they are not configured per profile or per repository.

---

## Add a narrow rule

In GDP Desktop, open Settings → Automation & Execution and locate Allowed Commands (Global Auto-Run Allowlist) and Blocked Commands (Global Fail-Closed Blocklist).
Both lists are stored locally in the current Desktop installation and apply across its repositories. They are not per-profile lists or per-repository consent grants, and should not be assumed to sync to another linked device.

**Allowed Commands.**

Allowed Commands controls which commands Auto-Run may execute after a repository has its own explicit Auto-Run grant. An empty list adds no extra allowlist filter; otherwise a command must match an allowed prefix unless Run Everything or Hold My Beer is active. Other local safety and execution checks still apply.

**Blocked Commands.**
Blocked Commands is a fail-closed list. A matching prefix blocks commands across repositories, including manual runs; it takes priority over an allowed prefix and remains effective in Hold My Beer.

## Resolve rules and consent

Always Run executes the current command or selected suggested check immediately. Only after successful execution and policy validation does GDP add its extracted command prefix to Global Allowed Commands. This changes the local installation-wide allowlist; it does not grant Auto-Run consent to a repository.
Manual, Assisted, Scoped Autopilot and Hold My Beer are automation profiles, not separate command lists. Auto-Run and Auto-Apply still require their own per-repository consent. Run All executes pending suggested checks; Run Everything is a separate setting that expands unattended bounded checks only for repositories with the required grants.
Use the narrowest command prefix you need. An allowlist match satisfies only that command-list check; it does not make a script safe or bypass repository consent, network policy, isolation, risk controls or other execution restrictions.

## Test and maintain rules

Use Run for one reviewed manual command and Run All for pending suggested checks. Read each command's own result. A policy-blocked command did not run; a nonzero exit code after execution means the command ran and reported a failure.
Always Run is not a silent shortcut for all suggested checks; it runs the selected command or check now and may add a prefix only after successful execution and policy validation.

> **Surface:** `desktop` · **Category:** `how-to` · **Source Reviewed:** 2026-12-07
