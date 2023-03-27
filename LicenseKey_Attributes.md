# LicenseKey.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `storeId`

The ID of the store this license key belongs to.

``` swift
public let storeId: Int
```

### `customerId`

The ID of the customer this subscription belongs to.

``` swift
public let customerId: Int
```

### `orderId`

The ID of the order associated with this license key.

``` swift
public let orderId: Int
```

### `orderItemId`

The ID of the order item associated with this license key.

``` swift
public let orderItemId: Int
```

### `productId`

The ID of the product associated with this license key.

``` swift
public let productId: Int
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

### `key`

The full license key.

``` swift
public let key: String
```

### `keyShort`

A “short” representation of the license key, made up of the string “XXXX-” followed by the last 12 characters of the license key.

``` swift
public let keyShort: String
```

### `activationLimit`

The activation limit of this license key.

``` swift
public let activationLimit: Int
```

### `instancesCount`

A count of the number of instances this license key has been activated on.

``` swift
public let instancesCount: Int
```

### `disabled`

Has the value `true` if this license key has been disabled.

``` swift
public let disabled: Int
```

### `status`

The status of the license key. One of `inactive`, `active`, `expired`, `disabled`.

``` swift
public let status: String
```

### `statusFormatted`

The formatted status of the license key.

``` swift
public let statusFormatted: String
```

### `expiresAt`

An ISO-8601 formatted date-time string indicating when the license key expires. Can be `null` if the license key is perpetual.

``` swift
public let expiresAt: String?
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
