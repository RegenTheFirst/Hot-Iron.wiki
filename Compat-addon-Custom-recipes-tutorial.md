This page will guide you through creating compatibility addons for other mods using Hot Iron's processing mechanics


## Basic Recipes

Most of Hot Iron's recipe types (Heating, Polishing, Cooling, Copping, Smelting using a Kiln) have the same file structure with you only needing to define a single input and a single output value (You can define ammount of output items for most recipes)

`{
  "type": "hot_iron:chopping",
  "ingredients": [
    {
      "tag": "minecraft:logs"
    }
  ],
  "output": {
    "item": "hot_iron:timber",
    "count": 4
  }
}`

#### You can find mod's recipe files to use as an example in this repository in data/hot_iron/recipes

Recipes for Forging (Crafting using a Smithing Anvil) work slightly differenrly. They have 9 input values instead of 1, each line corresponds to Anvil's 3x3 grid slot, starting from the left slot of the most upper row
