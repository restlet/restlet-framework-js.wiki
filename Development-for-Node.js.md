## Sub-modules organization

Here are the organization in modules for the Nodejs distribution of Restlet:

* restlet-core - All classes in the package org.restlet.
* restlet-data - All classes in the package org.restlet.data.
* restlet-engine - All classes in the package org.restlet.engine and its sub-packages.
* restlet-representation - All classes in the package org.restlet.representation.
* restlet-resource - All classes in the package org.restlet.resource.
* restlet-util - All classes in the package org.restlet.util.

There is a problem with nodejs with this organization since there are some cyclic dependencies

Here are some pointers regarding cyclic dependencies in Nodejs:

* [Circular Dependencies In Node] (http://carlwoodward.com/circular-dependencies-in-node)
* [Node.js - module caching, partially done objects, and cyclical dependencies?](http://stackoverflow.com/questions/6288481/node-js-module-caching-partially-done-objects-and-cyclical-dependencies)