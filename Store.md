# Store

Everything in Lemon Squeezy belongs to a store. Each store can have multiple products, orders, discounts etc. and is billed separately. You can create a new store via the [Lemon Squeezy Dashboard](https:​//app.lemonsqueezy.com/settings/store/new).

``` swift
public struct Store: Codable, Identifiable 
```

A store can have many [Products](https://docs.lemonsqueezy.com/api/products), [Orders](https://docs.lemonsqueezy.com/api/orders), [Subscriptions](https://docs.lemonsqueezy.com/api/subscriptions), [Discounts](https://docs.lemonsqueezy.com/api/discounts) and [License Keys](https://docs.lemonsqueezy.com/api/license-keys).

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
