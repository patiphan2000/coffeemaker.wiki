This document explains the various activities performed as part of the Testing of the *Coffee maker* application


### Application Overview
   ***Coffee maker*** is an application that simulates the coffee maker machine. The coffee maker can make a coffee based on the *recipe*, each recipe has a different name, prices and proportion of ingredients. Users can make a coffee by choosing one of the existing recipes and given an amount of money then get the change when the coffee maker successfully makes a coffee.

---
### Testing Scope
- In Scope
- Out of Scope
- Items not tested

---
### Metrics
- No. of test cases passed/failed

   | No. of Test Cases       | Pass           | Failed  |
   | ------------- |:-------------:| -----:|
   | 32 | 26 | 6 |
*you can checkout all the test at [test cases list(not finish yet, don't click!!)](https://www.youtube.com/watch?v=dQw4w9WgXcQ)*

- Requirement Traceability Matrix

   | Requirement ID | Requirement description | Test Cases |
   | :------------: |:-------------:|:-----:|
   | 1 | Recipe name must be unique | 1 |
   | 2 | Only three recipes may be added to the CoffeeMaker | 2 |
   | 3 | Price must be handled as an integer | 3 |
   | 4 | A recipe may be deleted from the CoffeeMaker only if it exists | 4, 5 |
   | 5 | A recipe may be edited in the CoffeeMaker if it exists | 6, 7 |
   | 6 | When edit a recipe, a recipe name may not be changed | 8 |
   | 7 | The inventory is measured in integer units | 9-25 |
   | 8 | Inventory may only be removed from the CoffeeMaker <br/>by purchasing a beverage | 28 |
   | 9 | Check Inventory to display units of each item in the inventory | 26-28 |
   
---
### Recommendations
work

---
### Exit Criteria
stop testing - **Y E S**

---
### Conclusion
work is done!!
