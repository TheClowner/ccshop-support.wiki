## Player Commands

- **`/ccshop`**    
  Show a help page, including the sign formatting. 
  > Permission `ccshop.user`    

- **`/ccshop manage`**    
  Open a main shop manager GUI
  > Permission `ccshop.user`    

- **`/ccshop manage [id]`**    
  Open the management GUI for a specific shop ID.     
  > Permission `ccshop.user`    

- **`/ccshop stockcheck`**    
  Open the stock checker GUI.
  > Permission `ccshop.user`    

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
- `ccshop.user` - access user commands
- `ccshop.user.setlang` - allow users to select their own language
- `ccshop.createshop` - allow a player to create shops
- `ccshop.admin` - access admin commands
- `ccShop.bypass.shopProtection` - allows bypassing of sign and chest protection for shops