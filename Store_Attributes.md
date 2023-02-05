# Store.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `name`

The name of the store.

``` swift
public let name: String
```

### `slug`

The slug used to identify the store.

``` swift
public let slug: String
```

### `domain`

The domain of the store in the format `{slug}.lemonsqueezy.com`.

``` swift
public let domain: String
```

### `url`

The fully-qualified URL for the store (e.g. `https:​//{slug}.lemonsqueezy.com`).

``` swift
public let url: String
```

### `avatarUrl`

The URL for the store avatar.

``` swift
public let avatarUrl: String
```

### `plan`

The current billing plan for the store (e.g. `fresh`, `sweet`).

``` swift
public let plan: String
```

### `country`

The [ISO 3166-1](https:​//en.wikipedia.org/wiki/ISO_3166-1_alpha-2) two-letter country code for the store (e.g. US, GB, etc).

``` swift
public let country: String
```

### `countryNicename`

The full country name for the store (e.g. `United States`, `United Kingdom`, etc).

``` swift
public let countryNicename: String
```

### `currency`

The [ISO 4217](https:​//en.wikipedia.org/wiki/ISO_4217) currency code for the store (e.g. `USD`, `GBP`, etc).

``` swift
public let currency: String
```

### `totalSales`

A count of the all-time total sales made by this store.

``` swift
public let totalSales: Int
```

### `totalRevenue`

A positive integer in cents representing the total all-time revenue of the store in USD.

``` swift
public let totalRevenue: Int
```

### `thirtyDaySales`

A positive integer in cents representing the total revenue of the store in USD in the last 30 days.

``` swift
public let thirtyDaySales: Int
```

### `thirtyDayRevenue`

A count of the sales made by this store in the last 30 days.

``` swift
public let thirtyDayRevenue: Int
```

### `createdAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was created.

``` swift
public let createdAt: String?
```

### `updatedAt`

An [ISO-8601](https:​//en.wikipedia.org/wiki/ISO_8601) formatted date-time string indicating when the object was last updated.

``` swift
public let updatedAt: String?
```
