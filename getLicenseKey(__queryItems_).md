# getLicenseKey(\_:queryItems:)

Get a single license key by ID.

``` swift
public func getLicenseKey(_ licenseKeyId: LicenseKey.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - licenseKeyId: The ID of the license key you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `LicenseKey`.
