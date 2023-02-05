# getCheckout(\_:queryItems:)

Get a single checkout by ID.

``` swift
public func getCheckout(_ checkoutId: Checkout.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - checkoutId: The ID of the checkout you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `Checkout`.
