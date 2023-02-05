# Checkout.ProductOptions

``` swift
public struct ProductOptions: Codable 
```

## Inheritance

`Codable`

## Properties

### `name`

A custom name for the product

``` swift
public let name: String?
```

### `description`

A custom description for the product

``` swift
public let description: String?
```

### `media`

An array of image URLs to use as the product's media

``` swift
public let media: [String]?
```

### `redirectUrl`

A custom URL to redirect to after a successful purchase

``` swift
public let redirectUrl: String?
```

### `receiptButtonText`

A custom text to use for the order receipt email button

``` swift
public let receiptButtonText: String?
```

### `receiptLinkUrl`

A custom URL to use for the order receipt email button

``` swift
public let receiptLinkUrl: String?
```

### `receiptThankYouNote`

A custom thank you note to use for the order receipt email

``` swift
public let receiptThankYouNote: String?
```

### `enabledVariants`

An array of variant IDs to enable for this checkout. If this is empty, all variants will be enabled.

``` swift
public let enabledVariants: [Int]?
```
