# Order

In Lemon Squeezy, an [order](https:​//docs.lemonsqueezy.com/api/orders#the-order-object) is created when a customer purchases a product.

``` swift
public struct Order: Codable, Identifiable 
```

An order belongs to a [Store](https://docs.lemonsqueezy.com/api/stores) and can have many [Order Items](https://docs.lemonsqueezy.com/api/order-items), [Subscriptions](https://docs.lemonsqueezy.com/api/subscriptions) and [License Keys](https://docs.lemonsqueezy.com/api/license-keys).

## Inheritance

`Codable`, `Identifiable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

## Properties

### `id`

The unique identifier of this user.

``` swift
public let id: ID
```

### `type`

The type of the resource.

``` swift
public let type: String
```

### `attributes`

An object representing the resource data.

``` swift
public let attributes: Attributes
```
