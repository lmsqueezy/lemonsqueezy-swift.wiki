# Subscription.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `storeId`

The ID of the store this subscription belongs to.

``` swift
public let storeId: Int
```

### `customerId`

The ID of the customer this subscription belongs to.

``` swift
public let customerId: Int
```

### `orderId`

The ID of the order associated with this subscription.

``` swift
public let orderId: Int
```

### `orderItemId`

The ID of the order item associated with this subscription.

``` swift
public let orderItemId: Int
```

### `productId`

The ID of the product associated with this subscription.

``` swift
public let productId: Int
```

### `variantId`

The ID of the variant associated with this subscription.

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

### `userName`

The full name of the customer.

``` swift
public let userName: String
```

### `userEmail`

The email address of the customer.

``` swift
public let userEmail: String
```

### `status`

The status of the subscription. One of `on_trial`, `active`, `cancelled`, `expired`.

``` swift
public let status: String
```

### `statusFormatted`

The formatted status of the subscription.

``` swift
public let statusFormatted: String
```

### `cardBrand`

Lowercase brand of the card used to pay for the latest subscription payment. One of `visa`, `mastercard`, `american_express`, `discover`, `jcb`, `diners_club`. Will be empty for non-card payments.

``` swift
public let cardBrand: String
```

### `cardLastFour`

The last 4 digits of the card used to pay for the latest subscription payment. Will be empty for non-card payments.

``` swift
public let cardLastFour: String
```

### `pause`

An object containing the payment collection pause behaviour options for the subscription.

``` swift
public let pause: Pause?
```

### `cancelled`

A boolean indicating if the subscription has been cancelled.

``` swift
public let cancelled: Bool
```

### `trialEndsAt`

If the subscription has a free trial, this will be an [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the trial period ends.

``` swift
public let trialEndsAt: String?
```

### `billingAnchor`

An integer representing a day of the month (21 equals 21st day of the month). This is the day of which subscription invoice payments are collected.

``` swift
public let billingAnchor: Int
```

### `urls`

An object of customer-facing URLs for managing the subscription.

``` swift
public let urls: Urls
```

### `renewsAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating the end of the current billing cycle, and when the next invoice will be issued.

``` swift
public let renewsAt: String?
```

### `endsAt`

If the subscription has been cancelled, this will be an [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the subscription expires.

``` swift
public let endsAt: String?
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
