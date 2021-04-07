## Player Commands

| Command                            | Permission                | Description                                                  |
|------------------------------------|---------------------------|--------------------------------------------------------------|
| **`/ccshop`**                      | `ccshop.user`             | Show a help page, including the sign formatting.             |
| **`/ccshop manage`**               | `ccshop.user.manage`      | Open a main shop manager GUI. (Limited to shops within 16 blocks by default) |
| **`/ccshop manage [id]`**          | `ccshop.user.manage`      | Open the management GUI for a specific shop ID. (Limited to shops within 16 blocks by default) |
| **`/ccshop stockcheck`**           | `ccshop.user.stockcheck`  | Open the stock checker GUI.                                  |
| **`/ccshop setlanguage <langID>`** | `ccshop.user.setlang`     | Allows a user to select their language, if Multi-lingual support is enabled. See [language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for details. |

## Admin Commands
| Command                            | Permission                | Description                                                  |
|------------------------------------|---------------------------|--------------------------------------------------------------|
| **`/ccshopadm reload`**            | `ccshop.admin`            |  Reload the plugin configs.                                  |
| **`/ccshopadm setplayerlang <name> <langID>`** | `ccshop.admin` | Set a player's language, if multi-lingual support is enabled. See [language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for details. |

## All Permissions
| Permission                         | Description                      |
|------------------------------------|----------------------------------|
| **`ccshop.user`**                  | Access user commands.            |
| **`ccshop.user.createshop`**       | Allow creating player shops.     |
| **`ccshop.user.manage`**           | Allows users to manage their shops from `/ccshop manage` command. Limited to shops within 16 blocks of you. |
| **`ccshop.user.manage.remote`**    | Removes the distance limit on management command.  |
| **`ccshop.user.stockcheck`**       | Allows a user to access the stock checker for their shops. |
| **`ccshop.user.setlang`**          | Allow users to select their own language. |
| **`ccshop.admin`**                 | Access admin commands.            |
| **`ccShop.bypass.shopProtection`** | Allows bypassing of sign and chest protection for shops. |