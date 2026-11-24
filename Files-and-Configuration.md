**English** | [简体中文](配置与数据位置)

# Configuration and data

All paths below are relative to the game/server directory:

| Path | Purpose |
| --- | --- |
| `config/kineticcore/adventuresystems/curios.toml` | Accessory mechanics, currencies, exchange rules, and wallet settings. |
| `config/kineticcore/adventuresystems/currency_wallet_shop.toml` | Shared buy/sell definitions. |
| `config/kineticcore/adventuresystems/currency_wallet_shop_client.toml` | Local shop interface preferences. |
| `config/kineticcore/adventuresystems/ftb_item_client.toml` | Local task-jump option. |
| `config/kineticcore/adventuresystems/ftb_item_quest_bindings.json` | Local item-to-quest bindings. |
| `config/kineticcore/adventuresystems/ftb_quest_favorites.json` | Local quest favorites. |
| `config/kineticcore/adventuresystems/ftb_item_blacklist.json` | Local item filtering for quest navigation. |
| `config/kineticcore/adventuresystems/tips_settings.toml` | General tip settings. |
| `config/kineticcore/adventuresystems/tips/tips_<language>.json` | Language-specific tip content, including `en_us` and `zh_cn`. |

## Upgrading from the old layout

Adventure Systems 26.11.24 moves its files from the top level of `config/kineticcore/` and the old `tips/` directory when it loads the corresponding settings. The wallet shop and local shop preferences move at startup. A file already present at the new path takes precedence, and the conflicting old file stays at its previous path.

Open the shared configuration center with **F6**. Client pages such as HUD/navigation preferences are separate from server-authoritative mechanics and content. Accessory module switches require restarting; follow each page's apply notice for other settings. A client-side file edit does not override a remote server's rules. Player progression and wallet state are also runtime/save data, so copying the configuration directory alone is not a complete player-data backup.


---

[Tutorial](Tutorial) · [Home](Home)
