**English** | [简体中文](配置与数据位置)

# Configuration and data

All paths below are relative to the game/server directory:

| Path | Purpose |
| --- | --- |
| `config/kineticcore/curios.toml` | Accessory mechanics, currencies, exchange rules, and wallet settings. |
| `config/kineticcore/currency_wallet_shop.toml` | Shared buy/sell definitions. |
| `config/kineticcore/currency_wallet_shop_client.toml` | Local shop interface preferences. |
| `config/kineticcore/ftb_item_client.toml` | Local task-jump option. |
| `config/kineticcore/ftb_item_quest_bindings.json` | Local item-to-quest bindings. |
| `config/kineticcore/ftb_quest_favorites.json` | Local quest favorites. |
| `config/kineticcore/ftb_item_blacklist.json` | Local item filtering for quest navigation. |
| `config/kineticcore/tips_settings.toml` | General tip settings. |
| `config/kineticcore/tips/tips_<language>.json` | Language-specific tip content, including `en_us` and `zh_cn`. |

Open the shared configuration center with **F6**. Client pages such as HUD/navigation preferences are separate from server-authoritative mechanics and content. Accessory module switches require restarting; follow each page's apply notice for other settings. A client-side file edit does not override a remote server's rules. Player progression and wallet state are also runtime/save data, so copying the configuration directory alone is not a complete player-data backup.


---

[Tutorial](Tutorial) · [Home](Home)
