# getLicenseKeys(pageNumber:pageSize:queryItems:)

Returns a list of license keys.

``` swift
public func getLicenseKeys(pageNumber: Int = 1, pageSize: Int = 10, queryItems: [URLQueryItem] = [])
```

## Parameters

  - pageNumber: The page number to return the response for.
  - pageSize: The number of resources to return per-page.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing an array of `LicenseKey`.
