# getSubscription(\_:queryItems:)

Get a single subscription by ID.

``` swift
public func getSubscription(_ subscriptionId: Subscription.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - subscriptionId: The ID of the subscription you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `Subscription`.
