# Use GDP automation while you are away

> **Canonical Live Page:** https://methe.tech/help/gdp/keep-work-moving-while-you-are-away/  
> **Turkish Version:** [https://methe.tech/yardim/gdp/bilgisayar-basinda-degilken-ilerlemeye-devam-etme/](../../tr/help/help-work-away.md)  
> **MCP `doc_id`:** `help-work-away` · **Updated:** 2026-12-25

Review your effective automation policy, approved repositories, and Emergency Pause before stepping away—and supervise or pause live work from GDP Web on any device.

---

## Choose the scope before you leave

In Windows GDP Desktop **Inspect** or **[GDP Web](https://gdp.methe.tech)**, select the intended repository and check the **Auto-Apply**, **Auto-Run**, and **Run Everything** icon toggles (hover each toggle to read its exact tooltip description). **Scoped Autopilot** limits automation to repositories with explicit grants; **Hold My Beer** expands automation defaults across approved repositories after explicit confirmation. Always inspect the effective execution policy for the selected repository before stepping away.

## Check the rules and how to supervise or pause remotely

In **Settings → Automation** (available both in Windows GDP Desktop and remotely in **[GDP Web](https://gdp.methe.tech/settings)** for Windows, macOS, and Linux nodes), review **Allowed Commands**, **Blocked Commands**, repository consent, and the **Effective Execution Policy** card. Repository path fences, blocked commands, sandbox isolation, and network boundaries always remain enforced—even under Hold My Beer. Use **Emergency Pause All** locally or from GDP Web to halt unattended automation immediately.

A running local worker and an eligible queue item are separate conditions. Verify local Node and transport health in **Home → Health & Diagnostics** (Windows) or your Menu Bar / System Tray (macOS and Linux) before leaving. Through GDP Web, you can monitor live check streaming, approve pending terminal commands, inspect diffs, or pause automation from another computer or mobile browser while your host machine stays online.

## Read the results when you return

Open the intended repository in **Inspect** or **GDP Web**. Compare incoming items, the working-tree diff, and each individual check run's exit status and output. Reconcile any uncertain operation using its exact receipt before retrying, and verify Git publication or external deployments separately. Unattended automation never authorizes arbitrary actions outside your approved repository scope and local security boundaries.
