| Test ID | Test case name | Test Case description | Status |
|:---:|:---:|:---:|:---:|
| 1 | testDuplicateRecipeName | Recipe name have to be unique<br/>therefore add the recipe with existed name will not allow | pass |
| 2 | testFourRecipe | Only three recipes may be added to the CoffeeMaker<br/>and will not allow to add the 4th recipe | failed |
| 3 | testDecimalPriceRecipe | Recipe price must be handled as an integer<br/>therefore decimal price will not allow | pass |
| 4 | testDeleteRecipe | When recipe has been remove it will not existed in the RecipeBook<br/>and return the name of that recipe | pass |
| 5 | testDeleteGhostRecipe | When delete non-existent recipe it will return empty string | pass |
| 6 | testEditRecipe | When edited the recipe and make coffee, the price will be change | pass |
| 7 | testEditGhostRecipe | When edited the non-existent recipe<br/>the recipe in the RecipeBook will still be empty | pass |
| 8 | testEditRecipeName | When edited the recipe, the name of that recipe will be unchanged | failed |
| 9 | testAddPositiveCoffee | Adding a positive amount of coffee to the inventory | pass |
| 10 | testAddDecimalCoffee | Adding a decimal amount of coffee to the inventory | pass |
| 11 | testAddDecimalCoffee | Adding a negative amount of coffee to the inventory | pass |
| 12 | testAddInvalidCoffee | Adding a invalid amount of coffee to the inventory | pass |
| 13 | testAddPositiveMilk | Adding a positive amount of milk to the inventory | pass |
| 14 | testAddDecimalMilk | Adding a decimal amount of milk to the inventory | pass |
| 15 | testAddDecimalMilk | Adding a negative amount of milk to the inventory | pass |
| 16 | testAddInvalidMilk | Adding a invalid amount of milk to the inventory | pass |
| 17 | testAddPositiveSugar | Adding a positive amount of sugar to the inventory | failed |
| 18 | testAddDecimalSugar | Adding a decimal amount of sugar to the inventory | pass |
| 19 | testAddDecimalSugar | Adding a negative amount of sugar to the inventory | failed |
| 20 | testAddInvalidSugar | Adding a invalid amount of sugar to the inventory | pass |
| 21 | testAddPositiveChocolate | Adding a positive amount of chocolate to the inventory | pass |
| 22 | testAddDecimalChocolate | Adding a decimal amount of chocolate to the inventory | pass |
| 23 | testAddDecimalChocolate | Adding a negative amount of chocolate to the inventory | pass |
| 24 | testAddInvalidChocolate | Adding a invalid amount of chocolate to the inventory | pass |
| 25 | testAddAirInventory | Adding nothing to the inventory | pass |
| 26 | testCheckInitialInventory | Check the initial value of the inventory | pass |
| 27 | testCheckAddInventory | Check the inventory after add inventory | failed |
| 28 | testCheckInventoryAfterMakeCoffee | Check the inventory after make a coffee | failed |
| 29 | testMakeCoffee | Making a coffee with recipe and enough money | pass |
| 30 | testMakeCoffeeWithNoRecipe | Making a coffee with no recipe | pass |
| 31 | testDecimalMoney | Making a coffee with recipe and decimal amount of money | pass |
| 32 | testNotEnoughMoney | Making a coffee with recipe not enough money | pass |
| 33 | testOutOfInventoryCoffee | Making coffee when inventory is not enough to make | pass |
| 34 | testRecipeNegativeChocolate | create new recipe with negative chocolate value | pass |
| 35 | testRecipeInvalidChocolate | create new recipe with invalid chocolate value | pass |
| 36 | testRecipeNegativeCoffee | create new recipe with negative coffee value | pass |
| 37 | testRecipeInvalidCoffee | create new recipe with invalid coffee value | pass |
| 38 | testRecipeNegativeMilk | create new recipe with negative milk value | pass |
| 39 | testRecipeInvalidMilk | create new recipe with invalid milk value | pass |
| 40 | testRecipeNegativeSugar | create new recipe with negative sugar value | pass |
| 41 | testRecipeInvalidSugar | create new recipe with invalid sugar value | pass |
| 42 | testRecipeNegativePrice | create new recipe with negative price value | pass |
| 43 | testRecipeInvalidPrice | create new recipe with invalid price value | pass |