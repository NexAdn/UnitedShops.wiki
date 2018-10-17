UnitedShops's configuration files are currently separated in three parts:
* [Localization](https://github.com/NexAdn/unitedshops/wiki/Localization) files in the `locale` subfolder. These contain all message strings UnitedShops uses and can be translated into other languages as needed. Defaults to `locale/en_US.yml`.
* The main configuration file `config.yml`. Contains all uncategorized and global configuration values UnitedShops uses.
* The shop configuration file `shops.yml`. Contains the configuration of the admin shop.

## The main configuration file
### stats
* Values: `true` (enabled) / `false` (disabled)
* This parameter controls whether or not you want to submit some general information about your server (minecraft version, OS, player count, online/offline mode, java version, ...) to bStats. If you want to do me a favor and show me that you are using UnitedShops, please set this to `true`.

### iocale
* Values: Language code strings (e.g. `en_US`, `de_DE`, `en_AU`, ...)
* This parameter selects the localization file to use. This file must be present in the `locale` subdirectory. See [Localization](https://github.com/NexAdn/unitedshops/wiki/Localization) for more information.

### icons
* Values: Item type strings
* These parameters contain the icons used for the admin and user shop (the latter is currently not used as user shops are still WIP) when showing them in the shop selection window (`/shop`).

### configVersion
* DO NOT TOUCH
* This is version number indicating the configuration version. It might be used in the future if changes in the configuration format are intended to ensure backwards compatibility. I highly recommend not changing this value as it might break things in the future.