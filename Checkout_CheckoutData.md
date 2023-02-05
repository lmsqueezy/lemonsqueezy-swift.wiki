# Checkout.CheckoutData

``` swift
public struct CheckoutData: Codable 
```

## Inheritance

`Codable`

## Properties

### `email`

A pre-filled email address

``` swift
public let email: String?
```

### `name`

A pre-filled name

``` swift
public let name: String?
```

### `billngAddress`

Billing address

``` swift
public let billngAddress: BillingAddress?
```

### `taxNumber`

A pre-filled billing address zip/postal code

``` swift
public let taxNumber: String?
```

### `discountCode`

A pre-filled discount code

``` swift
public let discountCode: String?
```

### `custom`

An object containing any custom data to be passed to the checkout

``` swift
public let custom: [String?: String?]?
```
