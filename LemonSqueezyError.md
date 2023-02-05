# LemonSqueezyError

The error types relating to Lemon Squeezy instances and methods.

``` swift
public enum LemonSqueezyError: Error 
```

## Inheritance

`Error`, `LocalizedError`

## Enumeration Cases

### `UnknownError`

This error is thrown only when no other error type adequately matches encountered problem.

``` swift
case UnknownError(_ context: Any? = nil)
```

## Properties

### `errorDescription`

The human-readable description for the error.

``` swift
public var errorDescription: String? 
```
