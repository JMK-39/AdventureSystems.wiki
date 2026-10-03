**English** | [简体中文](钱包与兑换)

# Wallet and currency exchange

- Equip the wallet in Curios and press **U** to open it. Keeping the item only in the ordinary inventory is not the same as equipping it.
- Deposit and withdraw configured currency items, inspect balances, and exchange along the allowed conversion routes.
- Right-click while holding the wallet **without sneaking** to toggle its currency magnet. The magnet collects configured currencies, not arbitrary dropped items.
- Adjust the balance HUD's position and scale through the wallet HUD page.
- Eligible villager trade payment slots can be replenished from the equipped wallet; currencies marked manual-exchange-only still require the appropriate manual conversion.

Currency definitions use `item_id|value`, and exchange rules use `source_id->target_id`. The shipped definitions are:

```text
kubejs:gold_coin|1
kubejs:diamond_coin|100
kubejs:netherite_coin|1000
kubejs:monster_coin|10000
```

These IDs do not create the currency items. Supply them in the pack or replace them with registered items, then configure permitted exchange directions. The default monster coin is marked for manual exchange only.

[Tutorial](Tutorial) · [Home](Home)

On NeoForge, RS2 extraction and simulated availability obey the current holder's network EXTRACT permission on every operation. A binding does not grant that permission.
