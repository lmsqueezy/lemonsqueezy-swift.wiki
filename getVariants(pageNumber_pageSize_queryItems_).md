# getVariants(pageNumber:pageSize:queryItems:)

Returns a list of variants.

``` swift
public func getVariants(pageNumber: Int = 1, pageSize: Int = 10, queryItems: [URLQueryItem] = [])
```

## Parameters

  - pageNumber: The page number to return the response for.
  - pageSize: The number of resources to return per-page.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing an array of `Variant`.
