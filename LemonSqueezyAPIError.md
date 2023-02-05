# LemonSqueezyAPIError

An error returned from Lemon Squeezy API

``` swift
public struct LemonSqueezyAPIError: Codable, Hashable 
```

## Inheritance

`Codable`, `Hashable`, `LocalizedError`

## Properties

### `errors`

``` swift
public let errors: [ErrorDetail]?
```

### `error`

``` swift
public let error: String?
```

### `errorDescription`

The human-readable description for the error

``` swift
public var errorDescription: String? 
```
