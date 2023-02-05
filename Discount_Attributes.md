# Discount.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `storeId`

The ID of the store this discount belongs to.

``` swift
public let storeId: Int
```

### `name`

The name of the discount.

``` swift
public let name: String
```

### `code`

The discount code that can be used at checkout.

``` swift
public let code: String
```

### `amount`

The amount of discount to apply to the order. Either a fixed amount or a percentage depending on the value of `amountType`.

``` swift
public let amount: Int
```

### `amountType`

The type of the amount. Either `percent` or `fixed`.

``` swift
public let amountType: String
```

### `isLimitedToProducts`

Has the value `true` if the discount can only be applied to certain products/variants.

``` swift
public let isLimitedToProducts: Bool
```

### `isLimitedRedemptions`

Has the value `true` if the discount can only be redeemed a limited number of times.

``` swift
public let isLimitedRedemptions: Bool
```

### `maxRedemptions`

If `isLimitedRedemptions` is `true`, this is the maximum number of redemptions.

``` swift
public let maxRedemptions: Int
```

### `startsAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the discount is valid from. Can be null if no start date is specified.

``` swift
public let startsAt: String?
```

### `expiresAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the discount expires. Can be null if no expiration date is specified.

``` swift
public let expiresAt: String?
```

### `duration`

If the discount is applied to a subscription, this specifies how often the discount should be applied. One of `once`, `repeating`, `forever`.

``` swift
public let duration: String
```

### `durationInMonths`

If `duration` is `repeating`, this specifies how many months the discount should apply

``` swift
public let durationInMonths: Int
```

### `status`

The status of the discount. Either `draft` or `published`.

``` swift
public let status: String
```

### `statusFormatted`

The formatted status of the discount.

``` swift
public let statusFormatted: String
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

### `testMode`

A boolean indicating if the returned subscription object was created within test mode.

``` swift
public let testMode: Bool
```
