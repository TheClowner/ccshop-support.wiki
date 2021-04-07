## Player Commands

- **`/ccshop`**    
  Show a help page, including the sign formatting. 
  > Permission `ccshop.user`    

- **`/ccshop manage`**    
  Open a main shop manager GUI
  > Permission `ccshop.user.manage` (within 16 blocks) and `ccshop.user.manage.remote` (from anywhere)    

- **`/ccshop manage [id]`**    
  Open the management GUI for a specific shop ID.     
  > Permission `ccshop.user.manage` (within 16 blocks) and `ccshop.user.manage.remote` (from anywhere)    

- **`/ccshop stockcheck`**    
  Open the stock checker GUI.
  > Permission `ccshop.user.stockcheck`    

- **`/ccshop setlanguage <langID>`**     
  Allows a user to select their language, if Multi-lingual support is enabled.    
  See [language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for details.   
  > Permission `ccshop.user.setlang`    

## Admin Commands

- **`/ccshopadm reload`**    
  Reload the plugin configs.     
  > Permission `ccshop.admin`

- **`/ccshopadm setplayerlang <name> <langID>`**     
  Set a player's language to the given ID.    
  Only works if Multi-Lingual support is enabled.     
  See [language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for details.    
  > Permission `ccshop.admin`    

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