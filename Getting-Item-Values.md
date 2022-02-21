# Getting Item Values

## Get Items
Gets all of the item identifiers from a category.
### Syntax
```
shop_getItems(category)
```
### Example
```
set {_ids::*} to shop_getItems({_category})
```

## Get Item
Gets the true item from an identifier.

### Syntax
```
shop_getItem(category, identifier)
```
### Example
```
set {_item} to shop_getItem("Building Blocks", "Grass")
```

## Get Sell Price
Gets the sell price of an item.

### Syntax
```
shop_getSellPrice(category, identifier)
```
### Example
```
set {_sell} to shop_getSellPrice("Building Blocks", "Grass")
```

## Get Buy Price
Gets the purchase price of an item.

### Syntax
```
shop_getBuyPrice(category, identifier)
```
### Example
```
set {_buy} to shop_getBuyPrice("Building Blocks", "Grass")
```