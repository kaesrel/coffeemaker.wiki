### Setup/Preconditions
+ A coffee maker object and 4 Recipes are created beforehand.
+ For the test doubles, an inventory object and mock Recipebook are created beforehand.

| TestID | Name | Description | Passed? |
|--------|------|-------------|---------|
| TC1 | testAddInventory() | Test that the amount of ingredients are added correctly into inventory. | No |
| TC2 | testAddInventoryException() | Test that an InventoryException is thrown when improper arguments (such as negative or non-numeric string) are parsed. | Yes |
| TC3 | testMakeCoffee() | Test that a coffee is successfully and ingredients used correctly given that the recipe are valid. | Yes |
| TC4 | testMakeCoffeeWithoutEnoughIngredients() | Test that a coffee cannot be made without enough ingredients. The ingredients should not be modified and the change is the amount paid. | Yes |
| TC5 | testMakeCoffeeWithoutEnoughPayment() | Test that a coffee cannot be made without enough payment. The ingredients should not be modified and the change is the amount paid. | Yes |
| TC6 | testUseIngredients() | Test whether the amount of ingredients are used correctly and the inventory is displaying correct values. | No |
| TC7 | testNoMoreThan3Recipes() | Test that there can be only up to 3 recipes in the recipe book. | No |
| TC8 | testNoRecipeWithSameName() | Test that a new recipe with the same name cannot be added. | Yes |
| TC9 | testNoRecipeWithZeroPrice() | Test that the price of the recipe cannot be set to zero. | No |
| TC10 | testNoRecipeWithNegativePrice() | Test that the price of the recipe cannot be set to negative value. | Yes |
| TC11 | testDeleteRecipe() | Test that the recipe is deleted correctly. | No |
| TC12 | testDeleteNonExistentRecipe() | Test that recipes cannot be deleted if it does not exist. | No |
| TC13 | testEditRecipe() | Test that the recipe is edited correctly, and the values inside are changed correctly. The recipe name must not be changed. | No |
| TC14 | testCheckingInventory() | Test that the inventory checking displays the ingredients correctly. | Yes |
| TC15 | testAddCoffee() | Test that the coffee is added into inventory correctly and InventoryException is thrown when given invalid value(s). | Yes |
| TC16 | testAddMilk() | " " milk " " | Yes |
| TC17 | testAddSugar() | " " sugar " " | No |
| TC18 | testAddChocolate() | " " chocolate " " | Yes |
| TC19 | testSetInvalidIngredients() | Test that the inventory will not set invalid value to ingredients. | Yes |  
| TC20 | testMakeNonExistentCoffee() | Test that a coffee will not be created without a valid recipe. | Yes |
| TC21 | testEditNonExistentRecipe() | Test that a non-existent recipe cannot be edited, and no new recipe will be added/created upon editing a non-existent recipe. | Yes |
| TC22 | testMultipleCoffeeMaker() | Test that multiple coffee makers works independently and correctly. The variables must not be shared among coffee maker objects. | No |
| TC23 | testMockMakeCoffee() | Test that a coffee is made correctly and ingredients are used correctly. The amount of ingredients remaining must be correctly. | No |
| TC24 | testMockMakeCoffeeWithoutEnoughIngredients() | Test that the coffee will not be made without enough ingredients. The change (payment) returned must remain the same. | Yes |
| TC25 | testMockMakeCoffeeWithoutEnoughPayment() | " " enough payment. " " | Yes |
| TC26 | testMockMakeCoffeeWithNonExistentRecipe() | Test that the CoffeeMaker handles creating non-existent coffee correctly. | Yes |
| TC27 | testSpyRecipeCallCorrectly() | Test that the appropriate calls/invocations are made by Inventory to Recipe, especially for the getAmtXxx() method. | Yes |
