<p align="center">
  <img src="assets/hob-icon.svg" alt="hob logo" width="128">
</p>

<h1 align="center">hob</h1>

<p align="center">
  <strong>Work with your agents, not just through them.</strong><br>
  A local-first, privacy-first workspace for AI agents — for developers, office teams, and small businesses.
</p>

<p align="center">
  <a href="https://hob.app/download">Download</a> ·
  <a href="https://hob.app/for/private-ai">Private AI</a> ·
  <a href="https://hob.app/for/developers">For Developers</a> ·
  <a href="https://hob.app/docs/get-started">Docs</a> ·
  <a href="https://hob.app/compare">Compare</a> ·
  <a href="https://hob.app/trust">Trust &amp; Security</a> ·
  <a href="https://hob.app/pricing">Pricing</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://hob.app/screenshots/collaboration/workspace-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://hob.app/screenshots/collaboration/workspace-light.png">
    <img src="https://hob.app/screenshots/collaboration/workspace-light.png" alt="hob workspace showing an agent collaborating beside a live browser preview" width="900">
  </picture>
</p>

---

## Privacy as a guiding principle

Privacy is built into hob's architecture, not gated behind an enterprise tier or an opt-in toggle.

- **Local-first storage.** A single local Host process runs on macOS, Windows, Linux, or headless on a server you control. Workspaces, transcripts, turn provenance, and settings live in a local database on your own disk — never synced to a vendor cloud.
- **Zero-data-retention AI by default.** Every plan includes AI from hob backed only by zero-data-retention model providers and zero-data-retention web search (Brave). We do not log or store conversations or files, train models, or sell data.
- **Client-side request sealing.** Where a model provider supports it, hob encrypts each request on your machine before it leaves so only the model provider can read it — not hob or any server along the way.
- **End-to-end encrypted remote access.** Desktop clients, the browser IDE, and `hob mobile` (iOS/Android) connect to your Host over an end-to-end encrypted relay that forwards only ciphertext — or directly over your own network (LAN, VPN, Tailscale).
- **Secrets out of prompts.** Saved API keys and credentials are encrypted on disk with AES-256 and kept out of agent prompts. Saved web sign-ins fill browser fields directly without exposing passwords to the agent.
- **Verified updates and zero default telemetry.** Every update is verified with post-quantum NIST ML-DSA-87 signatures (macOS app notarized by Apple; Windows installer signed). hob runs no default tracking analytics, and if you cancel, your local database stays on your disk.

Details and subprocessor list: [Private AI](https://hob.app/for/private-ai) · [Trust & Security](https://hob.app/trust) · [Privacy Policy](https://hob.app/privacy).

---

## Architecture & developer features

hob is built as a local Go Host with thin Electron desktop clients, a browser IDE, `hob mobile`, and a headless server mode — all views of the same live session over one multiplexed transport.

- **Multi-agent, zero lock-in.** Run hob's included zero-retention AI, compatible local models (via OpenCode), or official CLIs (`Claude Code`, `Codex`, `OpenCode`, `Antigravity`, `Grok Build`) side by side in the same workspace.
- **Tiled workspaces & git worktrees.** Tile agent conversations, terminals, live web previews, diffs, code, Markdown, PDFs, Word documents, spreadsheets, and presentations side by side. Isolate parallel branches with git worktrees or share a checkout when agents should collaborate on the same tree.
- **Two-way workspace control.** Agents use the `hob` CLI to open panes, inspect live DOMs, operate web pages in view, point at exact lines/elements, annotate files, delegate to child agents, and message other agent panes. You mark up pages, PDFs, images, or diffs and take control of any pane at any time.
- **Turn-level provenance.** Commits, issues, and automation runs link automatically to the exact conversation turn that produced them, searchable in your local history months later.
- **Automations, skills, and webhooks.** Combine shell steps and agent steps into scheduled or on-demand automations with per-run records. Hosted webhooks trigger local automations with stored payloads encrypted to a key only your machine holds. Shared skills and automations require explicit human review before their first run.
- **Desktop control with explicit boundaries.** Opt-in per-app approval lets an agent work in other desktop apps with a one-click Stop control.

See [hob.app/for/developers](https://hob.app/for/developers) and [hob.app/compare](https://hob.app/compare) for comparisons with Conductor, Orca, Paseo, T3 Code, Claude Code desktop, the Codex app, and Cursor.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://hob.app/marketing/hob-simple-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://hob.app/marketing/hob-simple-light.png">
    <img src="https://hob.app/marketing/hob-simple-light.png" alt="hob simple mode for office work, documents, and team tasks" width="900">
  </picture>
</p>

---

## Why hob is paid (and not open source)

We have immense respect for open source software — hob builds on great open source tools and supports open source agents like OpenCode.

hob itself is paid software, not free or open source, for two reasons:

1. **Private AI by default costs money.** Every plan includes zero-data-retention inference out of the box. When private inference is not included by default, most people fall back to less private alternatives.
2. **Clear, aligned incentives.** Charging customers directly for the workspace keeps the relationship simple: you are the customer, not the product. It lets us build a more capable, more private AI workspace for developers and teams without accepting funding or monetization paths that pull against user privacy.

Your data always stays in a local database on your disk, and Enterprise plans can include source access or escrow. The first month of Pro is free with no card required — [see pricing](https://hob.app/pricing).

---

## Send feedback from the app

The fastest way to reach us is from inside hob. Select the smiley face in the top-right corner of the window.

- **Feedback:** Send praise, ideas, or anything else. A person reads every note.
- **Report a problem:** Describe what happened and what you expected. You can paste screenshots, and you can choose to attach system information and debug logs. If the problem needs more detail, select **Restart in debug**, reproduce the problem, and then send the report.

You choose what to attach. hob encrypts the report before it sends it. Add an email address if you want a reply.

## About this repository

This repository is the public issue tracker and feedback hub for hob. Use it to:

- Report bugs in released builds.
- Request features or workflow improvements.
- Ask usage questions that can help other users.
- Track public product issues.

Do not report security vulnerabilities in public issues. See [SECURITY.md](SECURITY.md) for the procedure.
