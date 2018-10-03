Localization is done via the respective language files inside the `locale` subdirectory. The locale can be set in the `config.yml` via the `locale` parameter (defaults to “en_US”).

The selected locale must have a file named similar or else localization will not work correctly.

The messages should be self-explanatory they consist of a string which can be formatted as needed. Minecraft color codes can be applied using vanilla color code syntax (§X, where X is the number/character representing the color code).

Additionally, some messages contain variables. These variables are of the form `${NAME}`, where NAME is the name of the variable. Each variable can be used once in a message string, but the order is not of importance. At runtime, these variables are replaced by whatever value is assigned to them. The name hints which value the variable will be replaced with (e.g. `${prevPageNo}` might get replaced with the number of the previous page, `${amount}` might get replaced with an amount of items).

There is one special message: `prefix`, which is put before any other message UnitedShops sends to players. You might want to adjust this prefix to match some common style your server is using for plugins or to rename the shop to something else (e.g. just `[Shop]` or `[Admin shop]`). If, of course, you want to advertise for this plugin passively, I'd be happy to see you using something like `[UnitedShops]` as prefix.