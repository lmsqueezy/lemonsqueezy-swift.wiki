# Product.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `storeId`

The ID of the store this product belongs to.

``` swift
public let storeId: Int
```

### `name`

The name of the product.

``` swift
public let name: String
```

### `slug`

The slug used to identify the product.

``` swift
public let slug: String
```

### `description`

The description of the product in HTML.

``` swift
public let description: String?
```

### `status`

The status of the product. Either `draft` or `published`.

``` swift
public let status: String
```

### `statusFormatted`

The formatted status of the product.

``` swift
public let statusFormatted: String
```

### `thumbUrl`

A URL to the thumbnail image for this product (if one exists). The image will be 100x100px in size.

``` swift
public let thumbUrl: String?
```

### `largeThumbUrl`

A URL to the large thumbnail image for this product (if one exists). The image will be 1000x1000px in size.

``` swift
public let largeThumbUrl: String?
```

### `price`

A positive integer in cents representing the price of the product.

``` swift
public let price: Int
```

### `payWhatYouWant`

Has the value `true` if this is a “pay what you want” product where the price can be set by the customer at checkout.

``` swift
public let payWhatYouWant: Bool
```

### `fromPrice`

If this product has multiple variants, this will be a positive integer in cents representing the price of the cheapest variant. Otherwise, it will be `null`.

``` swift
public let fromPrice: Int?
```

### `toPrice`

If this product has multiple variants, this will be a positive integer in cents representing the price of the most expensive variant. Otherwise, it will be `null`.

``` swift
public let toPrice: Int?
```

### `buyNowUrl`

A URL to purchase this product using the Lemon Squeezy checkout.

``` swift
public let buyNowUrl: String
```

### `priceFormatted`

A human-readable string representing the price of the product (e.g. $9.99).

``` swift
public let priceFormatted: String
```

### `createdAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was created.

``` swift
public let createdAt: String
```

### `updatedAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was last updated.

``` swift
public let updatedAt: String
```
