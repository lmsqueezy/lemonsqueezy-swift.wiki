# LemonSqueezyAPIDataAndIncluded

``` swift
public struct LemonSqueezyAPIDataAndIncluded<Resource: Codable, Included: Codable>: Codable 
```

## Inheritance

`Codable`

## Properties

### `data`

The requested object(s)

``` swift
public let data: Resource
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
