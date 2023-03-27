# getDiscountRedemption(\_:queryItems:)

Get a single discount redemption by ID.

``` swift
public func getDiscountRedemption(_ discountRedemptionId: DiscountRedemption.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - discountId: The ID of the discount you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `DiscountRedemption`.
