***Important Note**: While the following information is theoretically correct, it has not yet been properly tested if this will work in the context of changing mod-default recipes or adding recipes for enchantments from other mods. If you encounter any issues, please [raise an issue](https://github.com/whizvox/Precision-Enchanter/issues) with all the details you can.*

All enchantment recipes are data-based, meaning you don't need a 3rd-party mod in order to add more or even change enchantment recipes. All JSON files that define an enchantment recipe must be located in `data/<namespace>/enchantment_recipes`. The `<namespace>` part can be anything if you're not making an addon mod, but preferably it should be the mod ID of this mod, `precisionenchanter`. This is both to ensure consistency, and because trying to use the vanilla `minecraft` namespace, or no namespace at all, will result in a bunch of annoying warnings being printed to the logs.

## High-Level Description

An enchantment recipe contains a few properties:

- `ingredients` (**array**): the item ingredients used for the recipe. **must contain at least 1, but no more than 4**
  - `ingredient` (**object**):
    - `item` (**string**): an item ID
    - `tag` (**string**): an item tag
  - `count` (**int**): the number of items needed
- `cost` (**int**): the number of XP levels needed to craft the enchantment. 0 is allowed.
- `result` (**object**): the resulting enchantment
  - `enchantment` (**string**): the ID of the resulting enchantment
  - `level` (**int**): the level of the resulting enchantment instance, starting from 1 (i.e. Sharpness I needs a `level` of 1)

## The `ingredient` Property

The `ingredient` object is actually a vanilla Minecraft type, but isn't documented very clearly on the wiki, so here's my simple explanation. An ingredient can be defined by either an item ID or an [item tag](https://minecraft.fandom.com/wiki/Tag#Item_tags). If an ingredient should match to only a single item, then the item ID variant is to be used:

- item ingredient (**object**)
  - `item` (**string**): an item ID

If an ingredient should match to a group of items, then the item tag variant must be used:

- tag ingredient (**object**)
  - `tag` (**string**): an item tag

I don't know what happens if you define both the `item` and `tag` properties, but please don't do it.

## Example

Here's a good example recipe from the mod:

    {
      "ingredients": [
        {
          "ingredient": {
            "item": "minecraft:leather_boots"
          },
          "count": 1
        },
        {
          "ingredient": {
            "tag": "minecraft:wool"
          },
          "count": 4
        }
      ],
      "cost": 2,
      "result": {
        "enchantment": "minecraft:feather_falling",
        "level": 1
      }
    }

So this recipe has 2 ingredients, one which will only match Leather Boots, and the other defined by the `minecraft:wool` tag, which will match any wool blocks. It costs 2 levels to craft, and will result in the `minecraft:feather_falling` enchantment at level 1, which corresponds to Feather Falling I. Additionally, explicitly defining the `minecraft` namespace isn't necessary, as vanilla Minecraft will automatically add it if no namespace is defined.