# getStores(pageNumber:pageSize:)

Returns a list of stores.

``` swift
public func getStores(pageNumber: Int = 1, pageSize: Int = 10)
```

Equivalent to `GET /v1/stores`

## Parameters

  - pageNumber: The page number to return the response for.
  - pageSize: The number of resources to return per-page.

## Returns

A response object containing the requested `Store`.
