## Importing Restlet in the web page

After having installed Node.js and NPM, install from command line Restlet Framework for JavaScript as described below:

    npm install restlet

## Using Restlet to make requests

This section describes some use cases of Restlet/JS in Node.js.

### Executing a simple GET request and getting the result content as String.

    var restlet = require("restlet");
    var clientResource = new restlet.resource.ClientResource("http://localhost:8182/contact/1");
    clientResource.get(function(representation) {
        var content = representation.getText();
        (...)
    });

### Executing a simple GET request and getting the result content as object.

Using JSON format for data:

    var restlet = require("restlet");
    var clientResource = new restlet.resource.ClientResource("http://localhost:8182/contact/1");
    clientResource.get(function(representation) {
        var jsonRepresentation = new restlet.representation.JsonRepresentation(representation);
        var obj = jsonRepresentation.getObject();
        (...)
    });

Using XML format for data:

    var restlet = require("restlet");
    var clientResource = new restlet.resource.ClientResource("http://localhost:8182/contact/1");
    clientResource.get(function(representation) {
        var xmlRepresentation = new restlet.representation.XmlRepresentation(representation);
        var obj = xmlRepresentation.getObject();
        (...)
    });

### Using content negociation

    var restlet = require("restlet");
    var clientResource = new restlet.resource.ClientResource("http://localhost:8182/contact/1");
    clientResource.get(function(representation) {
        var content = representation.getText();
        (...)
    }, restlet.data.MediaType.APPLICATION_JSON);

### Sending content in a simple PUT request

    var restlet = require("restlet");
    var clientResource = new restlet.resource.ClientResource("http://localhost:8182/contact/1");
    var contact = {
             id: "1",
             lastName: "lastName",
             firstName: "firstName"
    }
    var jsonRepresentation = new restlet.representation.JsonRepresentation(contact);
    clientResource.put(jsonRepresentation, function(representation) {
        var jsonRepresentation = new restlet.representation.JsonRepresentation(representation);
        var obj = jsonRepresentation.getObject();
        (...)
    }, restlet.representation.MediaType.APPLICATION_JSON);
