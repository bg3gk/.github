![GateKit · Map · Extend · Automate](https://raw.githubusercontent.com/bg3gk/gatekit/main/assets/brand/banner.svg)

# GateKit for Baldur’s Gate 3

[GateKit](https://github.com/bg3gk/gatekit) is an ecosystem for playing with mods, building them in Rust and researching the game. Each profile has its own saves, settings and mod order.

**[Download Alpha 1](https://github.com/bg3gk/gatekit/releases/tag/v0.1.0-alpha.1)** · [Player guide](https://github.com/bg3gk/gatekit#getting-started) · [Build a mod](https://github.com/bg3gk/gatekit/tree/main/sdk) · [Explore the architecture](https://github.com/bg3gk/gatekit/blob/main/design/architecture.md)

## Official GateKit mods

| Mod | What it does |
| --- | --- |
| [<img src="https://raw.githubusercontent.com/bg3gk/mod-visible-equipment/main/package/banner.webp" width="320" alt="Visible Equipment in the inventory">](https://github.com/bg3gk/mod-visible-equipment) | **[Visible Equipment](https://github.com/bg3gk/mod-visible-equipment)** keeps both weapon sets and shields visible and lets you carry potions and scrolls on your belt. It uses GateKit’s equipment events, profile storage and localization. [Download the mod](https://github.com/bg3gk/mod-visible-equipment/releases/tag/v1.0.0-alpha.1) |

## Inside the ecosystem

- **Manager** installs packages and launches independent profiles on DX11 or Vulkan.
- **CLI and SDK** build, validate and package native and WebAssembly mods.
- **Workbench, Tadpole and Candlekeep** connect live observations to documented game behaviour.

The alpha supports Windows x64 and Steam build 27290467. Keep a backup of your saves.
Earlier experiments live in the [research archive](https://github.com/bg3gk/gatekit-old).

An independent fan project by [Gwynerva](https://github.com/Gwynerva) and contributors. Unaffiliated with Larian Studios.
