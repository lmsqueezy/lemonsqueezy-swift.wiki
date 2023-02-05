# Subscription.Pause

``` swift
public struct Pause: Codable 
```

## Inheritance

`Codable`

## Properties

### `mode`

Defines payment pause behaviour, can be one of:​

``` swift
public let mode: String
```

  - `void` - If you can't offer your services for a period of time (for maintenance as an example), you can void invoices so your customers aren't charged

  - `free` - Offer your subscription services for free, whilst halting payment collection.

### `resumesAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the subscription will continue collecting payments.

``` swift
public let resumesAt: String?
```
