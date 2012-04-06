## Sub-modules organization

Here are the organization in modules for the Nodejs distribution of Restlet:

* restlet-core - All classes in the package org.restlet.
* restlet-data - All classes in the package org.restlet.data.
* restlet-engine - All classes in the package org.restlet.engine and its sub-packages.
* restlet-representation - All classes in the package org.restlet.representation.
* restlet-resource - All classes in the package org.restlet.resource.
* restlet-util - All classes in the package org.restlet.util.

There is a problem with nodejs with this organization since there are some cyclic dependencies. This mainly comes from modules restlet-engine, restlet-data and restlet-core.

Restlet-core only uses restlet-engine through the Client class that uses the Engine one:

    configureHelper: function(helper) {
        if (this.helper!=null) {
            this.helper = helper;
            return;
        }
        if (this.protocols!=null && this.protocols.length>0) {
            if (engine.Engine.getInstance()!=null) {
                this.helper = engine.Engine.getInstance().createHelper(this);
            } else {
                this.helper = null;
            }
        } else {
            this.helper = null;
        }
    },

Restlet-data only uses restlet-engine through the CacheDirective class and its static methods that uses the HeaderConstants one:

    CacheDirective.extend({ 
        maxAge: function(maxAge) {
            return new CacheDirective(engine.HeaderConstants.CACHE_MAX_AGE,
                                                   maxAge.toString(), true);
        },
        (...)
    });

Here are some pointers regarding cyclic dependencies in Nodejs:

* [Circular Dependencies In Node] (http://carlwoodward.com/circular-dependencies-in-node)
* [Node.js - module caching, partially done objects, and cyclical dependencies?](http://stackoverflow.com/questions/6288481/node-js-module-caching-partially-done-objects-and-cyclical-dependencies)