# getStore(\_:queryItems:)

Return a single store.
Equivalent to `GET /v1/stores/:​id`

``` swift
public func getStore(_ storeId: Store.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - storeId: The ID of the store to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing an array of `Store`.
