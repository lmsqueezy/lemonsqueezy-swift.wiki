# getFile(\_:queryItems:)

Get a single file by ID.

``` swift
public func getFile(_ fileId: File.ID, queryItems: [URLQueryItem] = [])
```

## Parameters

  - fileId: The ID of the file you'd like to retrieve.
  - queryItems: An array of `URLQueryItem`, passed as query parameters.

## Returns

A response object containing the requested `File`.
