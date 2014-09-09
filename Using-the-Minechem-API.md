## Adding a decomposing recipe
RecipeAPI.addDecompositionRecipe(ItemStack input, String... outputs)

The outputs are parsed as "amount symbol", you can add multiple outputs.

eg. RecipeAPI.addDecompositionRecipe(myItemStack, "3 C", "2 ethanol")

The method also returns a bool if your recipe was added or not.


## Adding a synthesis recipe
addSynthesisRecipe(ItemStack output, boolean shaped, int energyCost, String... inputs)

The inputs are parsed the same way outputs in decomposing are parsed

eg. RecipeAPI.addSynthesisRecipe(myItemStack, false, 3000, "3 C", "2 ethanol")

For a shaped recipe you can use a blank string to leave a gap, order is top left to bottom right

eg. RecipeAPI.addSynthesisRecipe(myItemStack, true, 3000, "1 C", "1 C", "1 C", "", "1 ethanol", "", "", "1 ethanol", "")

The recipe will be following

![](http://puu.sh/bsho9/3cce97253a.png)

The method also returns a bool if your recipe was added or not.
