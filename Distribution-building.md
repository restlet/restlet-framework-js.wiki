The JavaScript edition is to build distributions for different environments such as browsers or Node.js. It leverages the features of the Restlet forge to comment / uncomment necessary portions of code and provides a build script to create distribution file(s).

To build the JavaScript edition, you must have installed Apache Ant 1.7+.

## Building for browsers

Go in the root directory of the org.restlet.js project and enter the following command:

    ant build.browser

If you build the distribution for tests, you can use the following command. The latter builds the distribution and directly copy then the target file under the tests project:

    ant install.browser.for.tests

