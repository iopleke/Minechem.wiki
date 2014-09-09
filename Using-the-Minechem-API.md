## Adding a decomposing recipe
RecipeAPI.addDecompositionRecipe(ItemStack input, String... outputs)</br>
The outputs are parsed as "amount symbol", you can add multiple outputs.</br>
eg. RecipeAPI.addDecompositionRecipe(myItemStack, "3 C", "2 ethanol")</br>
The method also returns a bool if your recipe was added or not.</br>


## Adding a synthesis recipe
addSynthesisRecipe(ItemStack output, boolean shaped, int energyCost, String... inputs)</br>
The inputs are parsed the same way outputs in decomposing are parsed</br>
eg. RecipeAPI.addSynthesisRecipe(myItemStack, false, 3000, "3 C", "2 ethanol")</br>
For a shaped recipe you can use a blank string to leave a gap</br>
eg. RecipeAPI.addSynthesisRecipe(myItemStack, true, 3000, "C", "C", "C", "", "ethanol", "", "", "ethanol", "")</br>
The recipe will be following</br>
[C][C][C]</br>