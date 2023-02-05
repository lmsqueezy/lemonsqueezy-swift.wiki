# Order.FirstOrderItem

An object containing first order item from the order.

``` swift
public struct FirstOrderItem: Codable 
```

## Inheritance

`Codable`

## Properties

### `orderId`

The ID of the order.

``` swift
public let orderId: Int
```

### `productId`

The ID of the product.

``` swift
public let productId: Int
```

### `variantId`

The ID for the product variant.

``` swift
public let variantId: Int
```

### `productName`

The name of the product.

``` swift
public let productName: String
```

### `variantName`

The name of the product variant.

``` swift
public let variantName: String
```

### `price`

A positive integer in cents representing the price of the order item in the order currency.

``` swift
public let price: Int
```

### `createdAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was created.

``` swift
public let createdAt: String
```

### `updatedAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was last updated.

``` swift
public let updatedAt: String
```
