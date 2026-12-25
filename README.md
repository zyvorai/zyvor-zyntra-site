<img src="docs/assets/hero.svg" width="100%" alt="Zyntra: Know the next best action, and why.">

# Zyntra

Zyntra is decision intelligence for infrastructure teams: live eBPF, GPU and host signals become ranked, explainable actions that a person approves. Changes are dry-run by default.

This repository hosts the public [download page](https://zyvorai.github.io/zyvor-zyntra-site/) and the Mac releases. The source code is not here.

## Quickstart

On a Mac with Apple silicon and macOS 15 or later, download [Zyntra-0.5.2.dmg](https://github.com/zyvorai/zyvor-zyntra-site/releases/tag/mac-v0.5.2) (release `mac-v0.5.2`, with a `.sha256` file). It is Developer ID signed and notarized by Apple.

## Container image and Helm chart

```
ghcr.io/zyvorai/zyntra:0.5.0
oci://ghcr.io/zyvorai/charts/zyntra
```

GitHub Container Registry currently asks for authentication for both, so they cannot be pulled anonymously (checked 2026-12-25). The Mac app is versioned separately: `0.5.0` above is the container image tag.

## License

**Free, with no order** ([Zyntra Site Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

Under the Zyntra Free Use Addendum, Zyntra is free to evaluate for 60 days (no production use) and free for your own internal operations on up to 3 nodes, production included; other use needs a commercial license beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md) from Zyvor AI Labs. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Price: INR 509,999 per cluster per year incl. 18% GST in India; US$5,145 per cluster per year excl. tax elsewhere. Buy: https://zyvor.dev/buy#zyntra. Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Sales: sales@zyvor.dev
