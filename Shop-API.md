# Shop API Documentation
This page will go over the functions used to create shops and get shop information.
# Shop Creation
## Register Category
Register a shop category.
### Syntax
```
shop_registerCategory(identifier, icon, slot)
```
### Example
```
shop_registerCategory("Building Blocks", grass block, 22)
```
## Register Item
Register an item into a category.
### Syntax
```
shop_registerItem(category, identifier, item, buy price, sell price)
```
### Example
```
shop_registerItem("Building Blocks", "Grass", grass block, 5, 0)
```
# Getting Category Values
## Get Categories
Returns a string list of categories.
### Syntax
```
shop_getCategories()
```
### Example
```
set {_categories::*} to shop_getCategories()
```
## Get Category Icon
Returns a string list of categories.
### Syntax
```
shop_getCategoryIcon(category)
```
### Example
```
set {_icon} to shop_getCategoryIcon("Building Blocks")
```
## Get Category Slot
Returns a string list of categories.
### Syntax
```
shop_getCategorySlot(category)
```
### Example
```
set {_slot} to shop_getCategorySlot("Building Blocks")
```
