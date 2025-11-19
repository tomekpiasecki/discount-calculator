Specification

Imagine there's an existing e-commerce system written in PHP. You are required to write a discount calculator in PHP.

Calculator should accept list of available discounts as an constructor argument and expose public method applying discounts for a given list of products and returning total value of the products.

Calculator must support the following types of discounts:
| Type                | Rule                                                          | Example                          |
| ------------------- | ------------------------------------------------------------- | -------------------------------- |
| Fixed discount      | -X <currency>                                                 | -100 PLN                         |
| Percentage discount | -X%                                                           | -10%                             |
| Volume discount     | -X <currency> if there is at least N products bought together | -100 EUR if there is at least 10 | 

Additionally discounts might be only applicable to specific products. You can assume that the product class has the following API:

```php
interface PriceInterface
{
    public function getAmount(): int ;

    public function getCurrency(): string ;
}

interface ProductInterface
{
    public function getCode(): string ;

    public function getPrice(): PriceInterface;

    public function getQuantity(): int ;
}
```

Currency should be an ISO 4217 code

For volume discounts, "at least 10 products bought together" means total quantity across all products in the cart (e.g., 5x Product A + 5x Product B).

The calculator should silently skip imcompatible discounts (currency mismatch).

If there are multiple discounts applicable to a single product the most beneficial for customer (the best one) should be applied.

For product-specific discounts, the discount configuration should contain list (array) of product codes the discount is applicable to.

The calculator should return final totals for all currencies present in the products list.

Percentage discounts should be applied to individual product prices (unit price × quantity).

Final total value cannot go below zero, it should be floored at 0.

If fixed discount amount is larger than the product price (e.g., -200 PLN discount on 100 PLN product) product price should be reduced to 0.

Percentage discount amount shouldn't be higher than 100%.

Invalid discount configurations should throw exceptions during construction.

For percentage discounts round the amounts to the nearest value.

The calculation method should return PriceCollection with single PriceInterface if all products have the same currency, or multiple PriceInterfaces if products have different currencies.