# Installation

> **Please note:** Only Spigot and Paper **1.14 to 1.16** are currently supported!

ccShop has two dependencies:
- [**Vault**](https://www.spigotmc.org/resources/vault.34315/)    
  Used to link into your economy.
- [**ProtocolLib**](https://www.spigotmc.org/resources/protocollib.1997/)    
  Used to make some of the GUIs function. Please use the **latest** version (4.6.0+) of ProtocolLib. 

Drop the ccShop-x.x.x.jar into your plugins folder, along with vault and protocollib, then restart your server.    
You can then configure ccShop how you like.

# Getting Started
ccShop should work immediately out of the box, without changing any settings.   
You only need to ensure you have the correct permissions.   

### Permissions
Anyone you wish to be able to make _**player**_ shops will need the `ccshop.create.playershop` permission.   
Anyone you wish to be able to buy or sell at shops will need the `ccshop.use.playershop` permission.   

To create _**admin**_ shops you will need the `ccshop.create.adminshop` and `ccShop.admin.manageAdminShop` permissions. 
To use the admin shop (ie. buy or sell from it) you'll need `ccshop.use.adminShop`.   

To access other admin commands, you need the `ccshop.admin` permission, and `ccShop.bypass.shopProtection` will let you bypass chest and sign protection for shops.

To access player commands (and remotely manage shops) you'll need `ccshop.user.*`

[View all Commands and Permissions](https://github.com/TheClowner/ccshop-support/wiki/Commands-Permissions)

### Creating a Shop
You can create a shop by placing a sign with **`[shop]`** on the top line.    
> Or **`[adminshop]`** to create admin shops. A chest is not required for admin shops. 
You can change what this first line text should be in lang.yml.   

**Right clicking** the sign will then open a **management GUI.**    
If the sign is near a chest or other storage container, the shop will automatically link with it, otherwise you can do this from the GUI.
 
You can also specify more on the sign, but these are all optional:    
> **Line 1:** `[shop]`   
> **Line 2:** Item Name or `auto`   
> **Line 3:** Item Price - the price for **each** item.   
> **Line 4:** `buy` or `sell` - whether this is a buy or sell shop   
> `auto` as an item name will add the items found in the shops storage.   

### Configuration
If you do want to change things, the configuration is split into several files:    
- **config.yml**: [View Default File](https://github.com/TheClowner/ccshop-support/blob/main/config.yml)    
  Misc/General settings.     
- **guiitems.yml**: [View Default File](https://github.com/TheClowner/ccshop-support/blob/main/guiitems.yml)    
  Change which items are used within the GUIs.    
- **limits.yml**: [View Default File](https://github.com/TheClowner/ccshop-support/blob/main/limits.yml)     
  Control limitations of player shops, eg. ban items, change how many chests you can link, etc.     
  > See the [Limits page](https://github.com/TheClowner/ccshop-support/wiki/Limits) for more info.    
- **lang.yml**:  [View Default File](https://github.com/TheClowner/ccshop-support/blob/main/lang.yml)    
  Control language options, including sign text and currency formatting.     
  > See the [Language page](https://github.com/TheClowner/ccshop-support/wiki/Language) for more info.    

These files can be reloaded with `/ccshopadm reload` (requires `ccshop.admin` permission)