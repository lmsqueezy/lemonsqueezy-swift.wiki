# OrderItem

In Lemon Squeezy, an order item represents a line item for an order that includes product, variant and price information.
See [documentation](https:​//docs.lemonsqueezy.com/api/order-items)

``` swift
public struct OrderItem: Codable, Identifiable 
```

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
