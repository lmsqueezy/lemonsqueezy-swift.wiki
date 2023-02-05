# LemonSqueezyAPIDataIncludedAndMeta

``` swift
public struct LemonSqueezyAPIDataIncludedAndMeta<Resource: Codable, Included: Codable, Meta: Codable>: Codable 
```

## Inheritance

`Codable`

## Properties

### `data`

The requested object(s)

``` swift
public let data: Resource
```

### `meta`

An object containing pagination information for paginated requests

``` swift
public let meta: Meta?
```

### `included`

Related resources that can be included in the same response by using the `include` query parameter.

``` swift
public let included: Included?
```

### `errors`

Any errors associated with the request

``` swift
public let errors: [LemonSqueezyAPIError]?
```
