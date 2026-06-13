## The Backslot
The backslot is a slot that acts as an extra hotbar slot, can be selected and doesnt drop on death.\
There are also two keybinds to acces it, more on those later.

## Keybinds
This mod adds 2 keybinds:
- Swap With Backslot: Swaps the item you are currently holding with the item in the backslot!
- Select Backslot Item: will make the item in the backslot act as if in the main hand,\
   allowing full usage of the item!

## Commands
If you are worried about players hiding items from admins in theire backslot, worry no more!\
This mod also adds 2 new admin commands:
- "/backslot_clear <PlayerName>": Clears the backslot of the specified player.
- "/backslot_check <PlayerName>": Shows admins what the player has in their backslot.

## Configuration
This mod also includes configuration options:
- Blacklisted/Whitelisted items/item tags: For changing what items should or should not go into the backslot
- Large Items: For items that use a larger model and thus need to be scaled up in the backslot.
- Should Drop Backslot Item On Death: For changing if items on your backslot drop after dying.

## Mod Compatibility
You can now add Compatibility for this mod using texturepacks or your mods assets folder!\
If you are making a item with a custom model, but it doesnt look good on the backslot, you can change that!\
Simply go under your namespace inside the assets folder then add a folder called "back_transforms" \
and inside there add a .json file named after your item's ID.

Example: "assets/your_mod_id/back_transforms/your_item.json"\
You can also do this for entire Item Tags, for example: "assets/your_mod_id/back_transforms/tags/your_tag.json"

Inside this json file you can edit how the item is shown, here you see the default settings:

![Default Json file](https://cdn.modrinth.com/data/cached_images/678a494f20b7dc03af6eadabb90cf13640a2cee7.png)

There is a mod that lets you automatically generate the json files called [Backslot Mod: Json Generator](https://modrinth.com/mod/backslot-mod-json-generator).\
There is also an Example ResourcePack that uses a tag called [Belt Bundles](https://modrinth.com/resourcepack/belt-bundles).
## Preview Picture
![Backslot Showcase](https://cdn.modrinth.com/data/FaerFwHL/images/590c4cd1c17534b84bc75000d4ddefaebb8e88e3.png)