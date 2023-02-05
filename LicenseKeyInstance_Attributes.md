# LicenseKeyInstance.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `licenseKeyId`

The ID of the license key this instance belongs to.

``` swift
public let licenseKeyId: Int
```

### `identifier`

The unique identifier (UUID) for this instance. This is the `instance_id` returned when [activating a license key](https:​//docs.lemonsqueezy.com/help/licensing/license-api#post-v1-licenses-activate).

``` swift
public let identifier: String
```

### `name`

The name of the license key instance.

``` swift
public let name: String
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
