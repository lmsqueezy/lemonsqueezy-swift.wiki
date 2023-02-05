# getVariant(\_:queryItems:)

Get a single variant by ID.

``` swift
public func getVariant(_ variantId: Variant.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - variantId: The ID of the variant you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `Variant`.
