# What is Git Diff Patcher?

> **Canonical Live Page:** https://methe.tech/help/gdp/what-is-gdp/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/gdp-nedir/](../../tr/help/help-what-is-gdp.md)  
> **MCP `doc_id`:** `help-what-is-gdp` · **Updated:** 2026-12-25

Git Diff Patcher (GDP) is a local-first verification and control plane for Git repositories on Windows, macOS, and Linux. You keep repository, terminal, and policy authority on your machine.

---

## Start locally on Windows, macOS, or Linux

Git Diff Patcher (GDP) runs natively on **Windows** (GDP Desktop workbench + local Node) and on **macOS Apple Silicon** and **Linux x86_64** (GDP Node + native Menu Bar / System Tray + CLI), paired with **[GDP Web](https://gdp.methe.tech)** for full cross-platform visual inspection, live terminal checks, and device settings. Open an approved Git repository—or even a regular project folder before Git initialization—paste or receive a diff, inspect what it changes, apply it safely, and run focused checks. GDP Free supports local work without a Me the Tech account.

## Connect an AI client when you need one

To work from ChatGPT, Claude, or another compatible remote MCP client, follow the [general MCP connection guide](https://mcp.methe.tech/gdp/mcp) and complete browser OAuth or the local Desktop handoff. The managed Gateway routes requests and results between your AI client and your authorized GDP node, while every file write, sandboxed check, selective Git publication, local model call (`local_model`), or zero-plugin local app action (`local_app`, such as Blender) remains governed by local policy on your machine.

## Follow the change from proposal to verification

Select the exact device and workspace, review the proposed diff with Patch Doctor preflight checks, and apply only when ready. Then inspect the working-tree diff, full repository files, and live check output in GDP Desktop or GDP Web. If you enable Scoped Autopilot or Hold My Beer automation, you explicitly control which repositories and actions are covered and can pause everything immediately with Emergency Pause.

## Read the result on your machine

A queued proposal, a patch written to disk, a passing sandboxed check, and a confirmed Git push are four separate events. Always use the local GDP evidence, working-tree diff, and exact check or publication receipts—never an assistant's summary alone—to determine what actually happened.
