# Installation

ccShop has two dependencies:
- [**Vault**](https://www.spigotmc.org/resources/vault.34315/)    
  Used to link into your economy.
- [**ProtocolLib**](https://www.spigotmc.org/resources/protocollib.1997/)    
  Used to make some of the GUIs function. Please use the **latest** version (4.6.0+) of ProtocolLib. 

Drop the ccShop-x.x.x.jar into your plugins folder, along with vault and protocollib, then restart your server.    
You can then configure ccShop how you like.

# Getting Started
ccShop should work immediately out of the box, without changing any settings.   

### Permissions
Anyone you wish to be able to make shops will need the `ccshop.user` permission as well as `ccshop.createshop`.

To access the admin commands, you need the `ccshop.admin` permission, and `ccShop.bypass.shopProtection` will let you bypass chest and sign protection for shops.

You can then create a shop by placing a sign with `[shop]` on the top line.    
Right clicking the sign will then open a management GUI.     
You can change what this first line text should be in lang.yml.

### Configuration
If you do want to change things, the configuration is split into several files:    
- **config.yml**:    
  Misc/General settings.     
- **guiitems.yml**:    
  Change which items are used within the GUIs.    
- **limits.yml**:    
  Control limitations of player shops, eg. ban items, change how many chests you can link, etc.     
  > See the [Limits page](https://github.com/TheClowner/ccshop-support/wiki/Limits) for more info.    
- **lang.yml**: 
  Control language options, including sign text and currency formatting.     
  > See the [Language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for more info.    

These files can be reloaded with `/ccshopadm reload` (requires `ccshop.admin` permission)