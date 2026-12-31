<img src="docs/assets/hero.svg" width="100%" alt="Zyntra: Know the next best action, and why.">

# Zyntra

**Signals in, a ranked and explained next action out, and a person says yes.**

Zyntra is decision intelligence for infrastructure teams: live eBPF, GPU and host signals become ranked, explainable actions that a person approves. Changes are dry-run by default.

This repository hosts the public [download page](https://zyvorai.github.io/zyvor-zyntra-site/) and the Mac releases. The source code is not here.

## Quickstart

On a Mac with Apple silicon and macOS 15 or later, download [Zyntra-0.5.2.dmg](https://github.com/zyvorai/zyvor-zyntra-site/releases/tag/mac-v0.5.2) (release `mac-v0.5.2`, with a `.sha256` file). It is Developer ID signed and notarized by Apple.

## Coming in the next version of the Mac app

Not in the 0.5.2 download.

- **Native screens** for Overview, Gaps, Plan, Simulate, Approvals, Audit and Ask Zyntra.
- **KPI detail**: history, what drives it and the actions that reach it.
- **Menu bar item** with what is off target and waiting for approval, and **notifications** you can switch on.
- **Audit export** to CSV.
- **A new app icon.**

## Container image and Helm chart

```
ghcr.io/zyvorai/zyntra:0.5.0
oci://ghcr.io/zyvorai/charts/zyntra
```

GitHub Container Registry currently asks for authentication for both, so they cannot be pulled anonymously (checked 2026-12-25). The Mac app is versioned separately: `0.5.0` above is the container image tag.

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
