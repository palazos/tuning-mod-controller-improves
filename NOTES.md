# tuning-mod-controller-improves

Winlator Tuning **Tuning Controller Improves** module (Modularization Context v3).

## Dual purpose

1. **Development / sync** — Kotlin implementation of the per-game controls behavior.
2. **On-demand install** — users install `controller-improves-module.zip` from GitHub Releases via **Tuning Modules**.

## Installable package (`controller-improves-module.zip`)

```
module.json
runtime.jar          # classes.dex (ControllerSidebar, plugin)
```

No native libraries. The profile editor and the sidebar layout stay in the product APK. Without this module, Ludashi's controls behavior is what runs.

The description in `module.json` starts with the reference text Dildo Controller Impl.

## Product wiring

- Catalog id: `controller-improves`
- Install path: `files/tuning-modules/controller-improves/`
- APK keeps SPI (`controllerimproves-api`) and `ControllerImprovesBridge` only
