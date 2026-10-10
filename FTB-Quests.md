**English** | [简体中文](FTB任务关联与提交)

# FTB Quests navigation and submission

| Default control | Action |
| --- | --- |
| **G** over an item in a supported GUI | Jump to an associated quest. |
| **Alt + G** over an item | Open the multi-quest selection flow. |
| **F6 → Adventure Systems → FTB page** | Enable/disable task jumping and open the binding editor. |

Bindings support item/tag targets and optional NBT matching. Local favorites and item blacklists help keep the quest picker useful. JEI support supplies hovered items when that integration is present. These bindings navigate existing quests; they do not create an FTB quest book.

The binding editor and multi-quest picker place Done at the upper left; the batch-submission dialog places Cancel there. These controls retain their existing return behavior, and the task lists, item grids, and submission fields keep their layout.

Batch submission has deliberate eligibility checks: the quest must be repeatable, contain a single supported resource-consuming item task with one accepted display item, and have a supported single reward. Crafting-only and task-screen-only tasks are excluded, and the player's team must be able to start the quest. It is not a universal bulk-complete button for every task type.

**Version-specific item data:** references to NBT on this page describe Forge 1.20.1. NeoForge 1.21.1 uses native data components. See [Versions and item data](Versions-and-Item-Data); old item NBT is not converted.

[Tutorial](Tutorial) · [Home](Home)
