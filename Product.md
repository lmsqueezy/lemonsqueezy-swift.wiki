# Product

In Lemon Squeezy, products describe the digital goods you offer to your customers.

``` swift
public struct Product: Codable, Identifiable 
```

A product belongs to a [Store](https://docs.lemonsqueezy.com/api/stores) and can have many [Variants](https://docs.lemonsqueezy.com/api/variants).

## Inheritance

`Codable`, `Identifiable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

## Properties

### `id`

The unique identifier of this product.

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
