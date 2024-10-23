# Paths

All enchantment recipes are data-based, meaning you don't need a 3rd-party mod in order to add more or even change enchantment recipes. All JSON files that define an enchantment recipe must have a file path of `data/<namespace>/enchantment_recipes/<path>.json`, where `<namespace>:<path>` is the recipe ID.

## Namespaces

A namespace is essentially a sort of identification string that is unique to the corresponding project. Everything in vanilla Minecraft uses the `minecraft` namespace. This mod uses the `precisionenchanter` namespace. Namespaces in the Minecraft codebase must contain only lowercase alphabetic letters, numbers, or underscores (`_`). Anything that doesn't conform to these restrictions will most likely not work!

## Recipe IDs

The ID for a recipe has 2 components to it: a namespace, as mentioned above, and a path. Here's an example of a recipe ID: `precisionenchanter:feather_falling_3`. In this example, `precisionenchanter` is the namespace, and `feather_falling_3` is the path. The path must follow the same naming convention as a namespace: only lowercase letters, numbers, or underscores (`_`). However, paths can also support forward slashes (`/`), which correlates to the folder in which the JSON file is located.

For example, recipes for all vanilla enchantments are stored in the `data/precisionenchanter/enchantment_recipes` folder, and thus do not contain any slashes. However, recipes for supported mods, such as Twilight Forest, are stored in `data/precisionenchanter/enchantment_recipes/twilightforest`. The JSON file containing the recipe for that mod's Chill Aura I enchantment is located at `data/precisionenchanter/enchantment_recipes/twilightforest/chill_aura_1.json`, and thus has a recipe ID of  `precisionenchanter:twilightforest/chill_aura_1`.

## Paths for Non-Conflicting New Recipes

The namespace should be unique to your project. If this project is a mod, the namespace should be the mod ID. If the project is a standalone datapack, then the namespace should include the project name somehow (i.e. a datapack named "Really Cool Minecraft" should have a namespace like `reallycoolminecraft`). The recipe ID doesn't really matter, as long as its valid, but it should reflect the enchantment and level.

## Paths for Replacing Pre-Existing Recipes

If you want to replace a pre-existing recipe, the path should match that of the recipe you want to replace. So if the full recipe ID is `precisionenchanter:aqua_affinity_1`, then the file path should be `data/precisionenchanter/enchanting_recipes/aqua_affinity_1.json`. You can see the recipe IDs that this mod defines [here](https://github.com/whizvox/Precision-Enchanter/tree/main/src/generated/resources/data/precisionenchanter/enchantment_recipes).

# Enchantment Recipe JSON Format

An enchantment recipe contains a few properties:

- `conditions` (**array**): any conditions that must be met for the recipe to be registered (optional)
  - `condition` (**string**): the name of the condition (see below)
  - `<condition paramters...>`
- `ingredients` (**array**): the item ingredients used for the recipe. **must contain at least 1, but no more than 4**
  - `ingredient` (**object**):
    - `item` (**string**): an item ID
    - `tag` (**string**): an item tag
  - `count` (**int**): the number of items needed
- `cost` (**int**): the number of XP levels needed to craft the enchantment. 0 is allowed.
- `result` (**object**): the resulting enchantment
  - `enchantment` (**string**): the ID of the resulting enchantment
  - `level` (**int**): the level of the resulting enchantment instance, starting from 1 (i.e. Sharpness I needs a `level` of 1)

# Conditions

A "condition" is a, well, condition that must be met for a recipe to be registered. If a condition fails, then the accompanying recipe is not registered.

## List of Conditions

### `mod_loaded`

- Whether the specified mod is loaded
- Parameter(s):
  - `mod_id` (**string**): The ID of the mod to check

### `tag_exists`

- Whether the specified item tag has at least 1 item
- This condition is deferred, as is relies on the tag registry
- Parameter(s):
  - `tag` (**string**): The ID of the item tag

### `apotheosis_module`

- Whether the specified Apotheosis module is enabled
- Tests false Apotheosis is not loaded or if no such module exists
- Parameter(s):
  - `module` (**string**): One of `spawner`, `garden`, `adventure`, `enchanting`, `potion`, or `village`

### `cofh_enabled`

- Whether the specified CoFH Core-based enchantment is enabled
- Tests true if CoFH Core is not loaded and for any non-CoFH Core-based enchantment
- This condition is deferred, as it relies the reading of server-side configuration files
- Parameter(s):
  - `enchantment` (**string**): The ID of the enchantment

### `not`

- Inverts the result of the specified condition
- Deferred if the specified term is deferred
- Parameter(s):
  - `term` (**object**): The condition to invert

## `and`

- Whether all conditions test true
- Deferred if any of the conditions are deferred
- Parameter(s):
  - `terms` (**array**): An array of condition objects

## `or`

- Whether at least 1 condition tests true
- Deferred if any of the conditions are deferred
- Parameter(s):
  - `terms` (**array**): An array of condition objects

## `xor`

- Whether all conditions test the same
- Deferred if any of the conditions are deferred
- Parameter(s):
  - `terms` (**array**): An array of condition objects

## Deferred Conditions

Some conditions cannot be tested immediately for one reason or another. For instance, the `tag_exists` condition relies on checking the tag registry, which isn't actually done until after enchantment recipes are loaded. For this reason, the testing of some conditions must be deferred until after the initial server data load process. Any conditions that are marked as "deferred" follow this special rule, and will test true upon initial data load.

Here's the timeline of events:

1. Server data loading begins
2. Enchantment recipes are scheduled to load
3. Any recipes that test true and have a deferred condition are put in a deferred list
4. Server data loading is finished
5. Some process wants to access an enchantment recipe
6. If there are any recipes in the deferred list, they are all tested properly
7. All recipes that fail their condition are removed from the registry
8. The deferred list is cleared

Now you can see why the official moniker is "lazily deferred", as the deferral isn't actually done until necessary.

# The `ingredient` Property

The `ingredient` object can be one of a few different things. An ingredient can be an item, an [item tag](https://minecraft.fandom.com/wiki/Tag#Item_tags), an item with partially-defined NBT data, or a few other things, [which you can read all about here](https://docs.minecraftforge.net/en/1.20.1/resources/server/recipes/ingredients/). What's listed below isn't an exhaustive list, but contains the most commonly-used options.

If an ingredient should match only one item, use the item type. Here's an example:


    "ingredient": {
      "item": "minecraft:diamond"
    }

If an ingredient should match to a group of items, use the item tag type. Here's an example:

    "ingredient": {
      "tag": "forge:gems/diamond"
    }

If an ingredient should contain NBT data, use the partial NBT type. Use a program like [NBT Studio](https://github.com/tryashtar/nbt-studio) to dumb the NBT data of an item. Here's an example:

    "ingredient": {
      "type": "forge:partial_nbt",
      "item": "minecraft:enchanted_book",
      "nbt": "{StoredEnchantments:[{id:\"minecraft:sharpness\",lvl:1s}]}"
    }

Note there's also a "strict" NBT type, but with how many mods like to insert their own NBT data into other items, it's best to use the partial NBT type unless you know what you're doing.

# Example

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