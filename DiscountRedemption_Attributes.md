# DiscountRedemption.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `discountId`

The ID of the discount this redemption belongs to.

``` swift
public let discountId: Int
```

### `orderId`

The ID of the order this redemption belongs to.

``` swift
public let orderId: Int
```

### `discountName`

The name of the discount.

``` swift
public let discountName: String
```

### `discountCode`

The discount code that was used at checkout.

``` swift
public let discountCode: String
```

### `discountAmount`

The amount of the discount. Either a fixed amount in cents or a percentage depending on the value of `discount_amount_type`.

``` swift
public let discountAmount: Int
```

### `discountAmountType`

The type of the `discount_amount`. Either `percent` or `fixed`.

``` swift
public let discountAmountType: String
```

### `amount`

A positive integer in cents representing the amount of the discount that was applied to the order (in the order currency).

``` swift
public let amount: Int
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
