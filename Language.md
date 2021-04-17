ccShop offers a multi-lingual language system.    
This allows you to offer multiple translations of plugin messages, and the player can select their own language.

By default however, this feature is disabled as only ENGLISH translations are supplied with the plugin. 

### Setting up Multiple Languages
Within the `lang.yml` config file you are able to set which languages you support,    
as well as change some of the global messages (i.e. currency format, sign text, etc.)

You'll need to enable the feature, and then add the languages to the list of `supportedLanguages`.    
Each language needs an ID and it's full name, eg `EN: "English"` or `DE: "Deutsch"`. 

```yaml
# Settings for Multi-Language support #
#######################################
MultiLingual:
  # Enable the multi-language support
  # Allows players to select a language with: /ccshop setlang [Name]
  # Or for an admin or console: /ccshopadm setlang [player] [name]
  # If not enabled, all players are given the default language defined below.
  enable: false

  # A List of languages supported.
  # A file is created for each in /lang/
  supportedLanguages:
  # ID: "Full Name"
    EN: "English"

  # The default language
  # used when a player has not selected their language
  # or if the MultiLingual feature is not enabled.
  defaultLanguage: "EN"
```

After changing your options, reload the plugin `/shopadm reload`.   
ccShop will then generate default translation files for each language which you can then edit. 

### Editing language files
All messages in ccShop can be modified, although they are split into two categories:

**Global Messages**    
Which includes, currency and date formatting and sign formats.   
These are found inside the `lang.yml` config file.

[View the default (English) file](https://github.com/TheClowner/ccshop-support/blob/main/lang.yml)

**Multi-Lingual messages**    
Which includes all chat messages and gui item names/lore.   
There is a separate file for each supported language, found in the `lang` folder. 

> Note: Gui item types are configured in `guiitems.yml`, while the item name and lore text is defined in the language files mentioned above. 

[View the example (English) file](https://github.com/TheClowner/ccshop-support/blob/main/lang/EN.yml)
