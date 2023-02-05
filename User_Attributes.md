# User.Attributes

An object representing the resources data.

``` swift
public struct Attributes: Codable 
```

## Inheritance

`Codable`

## Properties

### `name`

The name of the user.

``` swift
public let name: String
```

### `email`

The email address of the user.

``` swift
public let email: String
```

### `color`

A randomly generated hex color code for the user. We use this internally as the background color of an avatar if the user has not uploaded a custom avatar.

``` swift
public let color: String
```

### `avatarUrl`

A URL to the avatar image for this user. If the user has not uploaded a custom avatar, this will point to their Gravatar URL.

``` swift
public let avatarUrl: String
```

### `hasCustomAvatar`

Has the value `true` if the user has uploaded a custom avatar image.

``` swift
public let hasCustomAvatar: Bool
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
