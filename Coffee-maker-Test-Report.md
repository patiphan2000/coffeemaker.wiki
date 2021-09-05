This document explains the various activities performed as part of the Testing of the *Coffee maker* application

### Application Overview
   ***Coffee maker*** is the machine that can make a coffee. The Coffee maker can make a coffee based on the *recipe*, each recipe has a different name, prices and proportion of ingredients. Users can make a coffee by choosing one of the existing recipes and given an amount of money then get the change when the coffee maker successfully makes a coffee.

---
### Testing Scope
- **In Scope**: Unit Testing to model the functionality of the Coffee maker such as
    - Add a Recipe
    - Delete a Recipe
    - Edit a Recipe
    - Delete a Recipe
    - Add Inventory
    - Check Inventory
    - Purchase Beverage
- **Items not tested**: User interface such as machine status and hardware related part

---
### Metrics
- No. of test cases passed/failed

   | No. of Test Cases       | Pass           | Failed  |
   | ------------- |:-------------:| -----:|
   | 37 | 31 | 6 |

*you can checkout all the test at [[test cases list|Test cases]]*

- Requirement Traceability Matrix

   | Requirement ID | Requirement Title | Requirement description | Priority | Test Cases |
   | :------------: |:-----:|:-------------:|:-----:|:-----:|
   | 1 | Add a Recipe | Recipe name must be unique | 1 | 1 |
   | 2 | Add a Recipe | Only three recipes may be added to the CoffeeMaker | 1 | 2 |
   | 3 | Add a Recipe | Price must be handled as an integer | 1 | 3, 42, 43 |
   | 4 | Delete a Recipe | A recipe may be deleted from the CoffeeMaker only if it exists | 2 | 4, 5 |
   | 5 | Edit a Recipe | A recipe may be edited in the CoffeeMaker if it exists | 2 | 6, 7 |
   | 6 | Edit a Recipe | When edit a recipe, a recipe name may not be changed | 2 | 8 |
   | 7 | Add Inventory | The inventory is measured in integer units | 1 | 9-25 |
   | 8 | Add Inventory | Inventory may only be removed from the CoffeeMaker <br/>by purchasing a beverage | 1 | 11, 15, 19, 23 |
   | 9 | Check Inventory | Display units of each item in the inventory | 2 | 26-28 |
   | 10 | Purchase Beverage | The money must be an integer | 1 | 31 |
   | 11 | Purchase Beverage | If the beverage is in the RecipeBook <br/>and the user paid enough money <br/>the beverage will be dispensed <br/>and any change will be returned | 1 | 29 |
   | 12 | Purchase Beverage | The user will not be able to purchase a beverage <br/>if they do not deposit enough money into the CoffeeMaker | 1 | 32 |
   | 13 | Purchase Beverage | A user's money will be returned <br/>if there is not enough inventory to make the beverage | 1 | 33 |
   | 14 | Purchase Beverage | The user will not be able to purchase a beverage <br/>if the beverage is not in the RecipeBook | 1 | 30 |

---
### Exit Criteria
- [x] All test cases should be executed
- [ ] All defects should be verified and closed

---
### Conclusion
As the Exit criteria were not met, all the bug need to be resolve and all the defects need to be closed.
