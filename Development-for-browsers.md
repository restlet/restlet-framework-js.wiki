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