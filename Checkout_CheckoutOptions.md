# Checkout.CheckoutOptions

``` swift
public struct CheckoutOptions: Codable 
```

## Inheritance

`Codable`

## Properties

### `embed`

If true, show the checkout overlay

``` swift
public let embed: Bool
```

### `media`

If false, hide the product media

``` swift
public let media: Bool
```

### `logo`

If false, hide the store logo

``` swift
public let logo: Bool
```

### `desc`

If false, hide the product description

``` swift
public let desc: Bool
```

### `discount`

If false, hide the discount code field

``` swift
public let discount: Bool
```

### `dark`

If true, use the dark theme

``` swift
public let dark: Bool
```

### `subscriptionPreview`

If false, hide the "You will be charged..." subscription preview text

``` swift
public let subscriptionPreview: Bool
```

### `buttonColor`

A custom hex color to use for the checkout button

``` swift
public let buttonColor: String
```
