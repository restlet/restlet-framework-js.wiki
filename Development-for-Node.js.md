You can find here some specificities regarding the Restlet JS porting for Node.js.

## Sub-modules organization ##

Here are the organization in modules for the Nodejs distribution of Restlet:

* restlet-core - All classes in the package org.restlet.
* restlet-data - All classes in the package org.restlet.data.
* restlet-engine - All classes in the package org.restlet.engine and its sub-packages.
* restlet-representation - All classes in the package org.restlet.representation.
* restlet-resource - All classes in the package org.restlet.resource.
* restlet-util - All classes in the package org.restlet.util.

There is a problem with nodejs with this organization since there are some cyclic dependencies. This implies some partial module loading... This mainly comes from modules restlet-engine, restlet-data and restlet-core.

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

For the latter cycle, this can be solved by putting the HeaderConstants class in the restlet-util module. The building classes need to be updates in order to support adding of a single class (include/exclude). Following snippet describes example of such approach:

    core=org.restlet
    data=org.restlet.data
    engine=org.restlet.engine,org.restlet.engine.adapter,org.restlet.engine.headers,org.restlet.engine.util
    engine.excludes=org.restlet.engine.headers.HeaderConstants
    representation=org.restlet.representation
    resource=org.restlet.resource
    util=org.restlet.util
    util.includes=org.restlet.engine.headers.HeaderConstants

Here are some pointers regarding cyclic dependencies in Nodejs:

* [Circular Dependencies In Node] (http://carlwoodward.com/circular-dependencies-in-node)
* [Node.js - module caching, partially done objects, and cyclical dependencies?](http://stackoverflow.com/questions/6288481/node-js-module-caching-partially-done-objects-and-cyclical-dependencies)

## Resource attachment on routers ##

* Possibility #1

        var router = (...)
        router.attach("/test", { method: "GET", "extensions": [ "json" ] }, function() {
            (...)
        });

In this case, the function will automatically be added to the associated resource for the path if existing. In the other case, a new empty resource will be created with the function and added.

* Possibility #2

        var router = (...)
        router.attachGet("/test", { "extensions": [ "json" ] }, function() {
            (...)
        });

In this case, the function will automatically be added to the associated resource for the path if existing. In the other case, a new empty resource will be created with the function and added.

* Possibility #3

        var router = (...)
        router.attachGet("/test", {
            getRestletMethodsMapping: function() {
                return {
                    "myMethod": { method: "GET", "extensions": [ "json" ] }
                };
            },
            myMethod: function() {
            }
            (...)
        });

In this case, the object will automatically be added as a resource for the path if existing after transforming it as a "true" Restlet resource.