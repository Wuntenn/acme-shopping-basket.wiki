The pricing rules are structured as an object-literal. Doing adds an expressive nature to the rule content. The attributes in this object are the `products` and `promotions` keys.

The `products` attribute references an array of product objects. They are to be structured as follows:
```
  {
    productCode: 'FR1',
    name: 'Fruit tea',
    price: 3.11,
  }
```
- `productCode`: Is a string used to represent the product. This is commonly known as a SKU (stock keeping unit) code.
- `name`: This references a string version of the product name
- `price`: This references a number that represents the price of the product.

The example above represents the Fruit Tea product. It has been stored with the product code **FR1** and has a price of £3.11.


Errors:
