# How To Make Image Grid with WaterFlow struct with Dragging Functionality

HarmonyOS smart watch codelab for the ArkUI `WaterFlow` (masonry) layout. A `Navigation` root shows one `NavDestination` page with a two-column `WaterFlow` fed by a `LazyForEach` data source: each `FlowItem` gets a random height (80-180 vp, from a crypto-random generator), a background color, a "N <index>" label and one of four images from `rawfile/sections/`. When an item within 20 of the end appears, 100 more items are appended, so the list scrolls endlessly. The code has no drag-and-drop or reordering logic. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` > `NavDestination` |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.0.0(12) (`build-profile.json5`) |
| Kits | ArkUI (`WaterFlow`, `LazyForEach`, `@Reusable`), Crypto Architecture Kit through `@ohos.security.cryptoFramework` (`createRandom`) |
| Permissions | None |
| Dependencies | None (no OHPM packages) |
| Bundle name | `com.hmosdemos.wearable.how_to_make_draggable_masonry_grid` |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/NavigationRouter.ets` | `@Entry` page loaded by `EntryAbility`; `Navigation` in stack mode around `ExplorePage` |
| `pages/ExplorePage.ets` | `NavDestination` with a free-direction `Scroll` around `StickyPage` |
| `pages/StickyPage.ets` | `StickyPage` (builds `WaterFlowSections` that are never passed to the `WaterFlow`), `WaterFlowComponent` (the grid), `ReusableFlowItem` (`@Reusable` cell) |
| `utils/WaterFlowDataSource.ets` | `IDataSource` over a number array (starts with 0-99) with add, delete, move and reload helpers |
| `utils/SecureRandom.ets` | `secureRandomInt(min, max)` from `cryptoFramework.createRandom()` |
| `CommonConstants.ets` | Constants file carried over from a Huawei sample (Apache-2.0 header); not imported anywhere |
| `entry/src/main/resources/rawfile/sections/0.jpg` ... `3.jpg` | Cell images (`$rawfile('sections/<n>.jpg')`) |
| `AppScope/resources/base/media/pic1.jpg` | App icon (`app.json5` `icon: $media:pic1`) |

## Gotchas

- Cell heights and colors are indexed with `item % 100` and `item % 5` (only 5 of the 6 colors are used).
- The `LazyForEach` key generator returns the number item as the key; keep keys unique if you add reordering.
- To add real dragging, `WaterFlowDataSource.notifyDataMove` is already there; nothing calls it yet.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (target SDK API 20).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
