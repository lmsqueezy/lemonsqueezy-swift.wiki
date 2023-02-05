# OrderItem.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `orderId`

The ID of the order this order item belongs to.

``` swift
public let orderId: Int
```

### `productId`

The ID of the product associated with this order item.

``` swift
public let productId: Int
```

### `variantId`

The ID of the variant associated with this order item.

``` swift
public let variantId: Int
```

### `productName`

The name of the product.

``` swift
public let productName: String
```

### `variantName`

The name of the variant.

``` swift
public let variantName: String
```

### `price`

A positive integer in cents representing the price of this order item (in the order currency).

``` swift
public let price: Int
```

Note, for “pay what you want” products the price will be whatever the customer entered at checkout.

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
