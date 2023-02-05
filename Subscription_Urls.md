# Subscription.Urls

``` swift
public struct Urls: Codable 
```

## Inheritance

`Codable`

## Properties

### `updatePaymentMethod`

A pre-signed URL for managing payment and billing information for the subscription. This can be used in conjunction with [Lemon.js](https:​//docs.lemonsqueezy.com/help/lemonjs/what-is-lemonjs) to allow your customer to change their billing information from within your application. The URL is valid for 24 hours from time of request.

``` swift
public let updatePaymentMethod: String
```
