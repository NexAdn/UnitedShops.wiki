# General structure

The admin shop configuration is located in the `shops.yml` under the `shops:` key. Every shop or item must descend this key to be recognized.

The admin shop consists of shops and items. Each shop is a named category with an icon and provides storage for items. Items are a compound of an item type string and two prices for buying and selling the item indicated by the item type string.

Item type strings are either a simple Bukkit Material string (e.g. `COBBLESTONE`) or a Bukkit Material string followed by a colon and a damage/durability value (e.g. `DIAMON_SPADE:20`) representing an item of the given type with undefined amount.

In the following sections example values are the same as used in the default `shops.yml`.

## Shops
* Configuration key: Not of importance. The value is ignored, but must be unique in the parent compound (e.g. `myexampleshop` as the key in `shops` as the parent compound).
* `type: shop` The type must be shop for UnitedShops to recognize this compound (e.g. `myexampleshop`) as a shop.
* `title: STRING` The title can be chosen freely. This is what your shop is show as whenever it is referenced. A default color is applied to the title but it can be changed by manually inserting a Minecraft color code in the title.
* `icon: ITEMTYPE` The icon is an item used to display the shop in the UIs
* `items: COMPOUND` Compound containing all items and shops subordinate to this shop.

## Items
* Configuration key: ITEMTYPE. The value is the item type string of the item which is being sold and must be unique in the parent compunt (e.g. `LOG:0` inside `myexampleshop.items`)
* `type: item` The type must be item for UnitedShops to recogize this compound as an item.
* `buy: NUMBER` This is the price a player has to pay to buy one item of this type from the shop. If this number is negative, buying is disabled for this item.
* `sell: NUMBER` Same as buy, but for selling items to the shop.