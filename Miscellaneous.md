| MiscID | Name | Description | Used in (TestID and MiscID) |
|--------|------|-------------|-----------------------------|
| MC1 | ingredientString(...) | Formats the given ingredients into the Inventory.toString() format. | TC1, TC4, TC5, TC6, TC14, TC19, TC22, MC3 |
| MC2 | createRecipe(...) | This function is a helper to create recipe with desired values quickly. | TC4, TC6, TC8, TC13, TC22, TC23, TC24, TC25, TC27 |
| MC3 | inventoryAddTestHelper(...) | This is a subroutine to help test adding ingredient into the inventory. It does not support adding invalid ingredients. | TC15-18 |
| MC4 | inventoryExceptionTestHelper(...) | This is a subroutine to help test adding invalid ingredients. It expects at least 1 ingredient value to be invalid. | TC15-18 |