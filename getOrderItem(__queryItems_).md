# getOrderItem(\_:queryItems:)

Get a single order item by ID.

``` swift
public func getOrderItem(_ orderItemId: OrderItem.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - orderItemId: The ID of the order item you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `OrderItem`.
