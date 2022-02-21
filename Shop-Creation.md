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