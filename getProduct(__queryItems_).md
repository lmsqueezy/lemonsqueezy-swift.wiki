# getProduct(\_:queryItems:)

Get a single product by ID.

``` swift
public func getProduct(_ productId: Product.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - productId: The ID of the product you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `Product`.
