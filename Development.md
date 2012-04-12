This page corresponds to the global documentation regarding the development of the JavaScript edition.

## Processing hints

This section provides some hints regarding Restlet processing usable for the development of the JavaScript edition. The latter follows the same processing as the Java editions adapted to the JavaScript language.

### Client-side support

TODO

![Restlet client entities](http://farm8.staticflickr.com/7078/6924052954_c4faa0236f.jpg)

### Server-side support

TODO

## Specificities

Since the JavaScript language doesn't work exactly as Java, some parts of the Restlet framework are adapted. This section lists all these specificities.

### Request / response debugging handler

An handler has been added on the Engine class to have access to request / response content when a request is executed. The used connector provides these hints only using primitive types like string and integer.

    Engine.getInstance().setDebugHandler({
        beforeSendingRequest: function(url, method, headers, data) {
            (...)
        },
        afterReceivedResponse: function(status, statusCode, headers, data) {
            (...)
        }
    });

### Header writers

Since JavaScript doesn't support signature for functions / methods, append methods of header writers were renamed according to the arguments they accept:

* appendObject - for append method that handles a non primitive argument.
* appendCollection - for append method that handles a list of non primitve argument.
* appendValue - for append method that handles primitive arguments.

## Distribution building

The JavaScript edition is to build distributions for different environments such as browsers or Node.js. It leverages the features of the Restlet forge to comment / uncomment necessary portions of code and provides a build script to create distribution file(s).

To build the JavaScript edition, you must have installed Apache Ant 1.7+.

### Building for browsers

Go in the root directory of the org.restlet.js project and enter the following command:

    ant build.browser

If you build the distribution for tests, you can use the following command. The latter builds the distribution and directly copy then the target file under the tests project:

    ant install.browser.for.tests

We can notice that there are problems when using the Closure Compiler with Restlet JS. In fact, the compiler already provides Range and Metadata classes in externs (fileapi.js and w3c_range.js). To make build, we need to keep these two files in externs.zip but empty them. Doing that, the compilation levels whitespace and simple works but it remains problems with the level advanced.

### Building for Node.js

TODO