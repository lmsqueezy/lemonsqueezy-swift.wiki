# getOrder(\_:queryItems:)

Get a single order by ID.

``` swift
public func getOrder(_ orderId: Order.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - orderId: The ID of the order you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `Order`.
