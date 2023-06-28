## Player Commands

| Command                            | Permission                | Description                                                  |
|------------------------------------|---------------------------|--------------------------------------------------------------|
| **`/ccshop`**                      | `ccshop.user`             | Show a help page, including the sign formatting.             |
| **`/ccshop manage`**               | `ccshop.user.manage`      | Open a main shop manager GUI. (Limited to shops within configured range) |
| **`/ccshop manage [id]`**          | `ccshop.user.manage`      | Open the management GUI for a specific shop ID. (Limited to shops within configured range) |
| **`/ccshop stockcheck`**           | `ccshop.user.stockcheck`  | Open the stock checker GUI.                                  |
| **`/ccshop setlanguage <langID>`** | `ccshop.user.setlang`     | Allows a user to select their language, if Multi-lingual support is enabled. See [language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for details. |

## Admin Commands
| Command                            | Permission                | Description                                                  |
|------------------------------------|---------------------------|--------------------------------------------------------------|
| **`/ccshopadm reload [config\|all]`** | `ccshop.admin`            |  Reload the plugin configs. `all` will also reload all shop data (recent changes may be lost). |
| **`/ccshopadm setplayerlang <name> <langID>`** | `ccshop.admin` | Set a player's language, if multi-lingual support is enabled. See [language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for details. |

## All Permissions
#### Player Permissions
| Permission                         | Description                                       |
|------------------------------------|---------------------------------------------------|
| **`ccshop.use.playershop`**        | Allow buying/selling from player shops.           |
| **`ccshop.use.adminshop`**         | Allow buying/selling from admin shops.            |
| **`ccshop.create.playershop`**     | Allow creating player shops.                      |
| **`ccshop.user`**                  | Access basic user commands.                       |
| **`ccshop.user.*`**                | Gives all User permissions listed below.          |
| **`ccshop.user.manage`**           | Allows users to manage their shops from `/ccshop manage` command. Limited to shops within a configurable range (unlimited by default). |
| **`ccshop.user.stockcheck`**       | Allows a user to access the stock checker for their shops. |
| **`ccshop.user.setlanguage`**      | Allow users to select their own language.         |

#### Staff Permissions
| Permission                         | Description                                       |
|------------------------------------|---------------------------------------------------|
| **`ccshop.admin`**                 | Access admin commands.                            |
| **`ccshop.create.adminshop`**      | Allow creating admin shops.                       |
| **`ccShop.admin.manageAdminShop`** | Allow managing admin shops.                       |
| **`ccShop.bypass.*`**              | Bypass all protection and limits.                 |
| **`ccShop.bypass.shopprotection`** | Allows bypassing of sign and chest protection for shops. |
| **`ccshop.bypass.shoplimit`**      | Allows bypassing the shop limit.                  |
| **`ccshop.bypass.managerange`**    | Removes the distance limit on management command. |
