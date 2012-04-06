## Different profiles for browser support

The Restlet JS support for browser provides several profiles:

### Smallest profile

Restlet core processing and basic and conneg headers.  Following headers are supported:

* Accept
* Accept-Language
* Authorization (manual and base64-based HTTP BASIC authentication)
* Content-Language
* Content-Length
* Content-Location
* Content-Type
* Cookie
* Location
* Set-Cookie and Set-Cookie2
* WWW-Authenticate
* X-HTTP-Method-Override

### Small profile

Smallest profile and caching support. Following additional headers are supported:

* Cache-Control
* Date
* Host
* Last-Modified
* Referer
* Server

### Medium profile

Small profile and conditional header support. Following additional headers are supported:

* ETag
* If-Match
* If-Modified-Since
* If-None-Match
* If-Unmodified-Since

### Maximum profile

All headers are supported.

## Handling cross domain

### JSONP support

This feature is enabled with the application/jsonp media type and calls with only get methods are supported.

* Using the APPLICATION_JSONP media type.
* If this media type is used and the method is GET, the JSONP support is enabled in the ClientCall.
* A temporary function is created to handle the callback.
* A script element is added with the URL.
* These two elements are removed when processing ends.

## Web sockets support

TODO

## Known issues

TODO