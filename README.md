> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-make-draggable-masonry-grid/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How To Make Image Grid with WaterFlow struct with Dragging Functionality

This codelab demonstrates how to implement a dynamic, draggable image grid for HarmonyOS wearables. You’ll learn to build both grid and waterflow (masonry) layouts with smooth drag-and-drop reordering.

# Preview

<div>
  <img src="./imgs/grid.gif" width="25%">
</div>

# Use Cases

* **Grid Display**: Uniform image grid optimized for round screens.
* **Waterflow Display**: Masonry layout for variable-height content.
* **Dragging**: Long-press and drag to reorder items with visual feedback.

# Tech Stack

- **Languages**: ArkTS, TypeScript
- **Frameworks**: HarmonyOS SDK (Developer Preview)
- **Tools**: DevEco Studio 5.1.0.240SP1+
- **Libraries**: @kit.ArkUI

# Directory Structure

```entry/src/main/ets/
|--- entryability
|    |--- EntryAbility.ets
|--- entrybackupability
|    |--- EntryBackupAbility.ets

|--- pages
|    |--- ExplorePage.ets       
|    |--- NavigationRouter.ets   
|    |--- StickyPage.ets   
|       
|--- utils
|    |--- WaterFlowDataSource.ets     // Waterflow layout data source

````

# Constraints and Restrictions

## Supported Devices

* Huawei Watch 5
* Other HarmonyOS-compatible watches

# LICENSE

Image Grid with Dragging Functionality is distributed under the terms of the MIT License.
See the [LICENSE](/LICENSE) for more information.

