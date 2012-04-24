## Importing Restlet in the web page

    <script type="text/javascript" src="/js/jsonparser/json-minified.js"></script> 
    <script type="text/javascript" src="/js/restlet/restlet-browser.js"></script> 

## Using Restlet to make requests

This section describes some use cases of Restlet Framework for JavaScript in a browser.

### Executing a simple GET request and getting the result content as String.

    var clientResource = new ClientResource("/contact/1");
    clientResource.get(function(representation) {
        var content = representation.getText();
        (...)
    });

### Executing a simple GET request and getting the result content as object.

Using JSON format for data:

    var clientResource = new ClientResource("/contact/1");
    clientResource.get(function(representation) {
        var jsonRepresentation = new JsonRepresentation(representation);
        var obj = jsonRepresentation.getObject();
        (...)
    });

Using XML format for data:

    var clientResource = new ClientResource("/contact/1");
    clientResource.get(function(representation) {
        var xmlRepresentation = new XmlRepresentation(representation);
        var obj = xmlRepresentation.getObject();
        (...)
    });

### Using content negociation

    var clientResource = new ClientResource("/contact/1");
    clientResource.get(function(representation) {
        var content = representation.getText();
        (...)
    }, MediaType.APPLICATION_JSON);

### Sending content in a simple PUT request

    var clientResource = new ClientResource("/contact/1");
    var contact = {
             id: "1",
             lastName: "lastName",
             firstName: "firstName"
    }
    var jsonRepresentation = new JsonRepresentation(contact);
    clientResource.put(jsonRepresentation, function(representation) {
        var jsonRepresentation = new JsonRepresentation(representation);
        var obj = jsonRepresentation.getObject();
        (...)
    }, MediaType.APPLICATION_JSON);

### Using JSONP to make GET request

    var url= "http://query.yahooapis.com/v1/public/yql";
    var clientResource = new ClientResource(url);
    clientResource.addQueryParameter("q", "select * from weather.forecast where location=10504");
    clientResource.addQueryParameter("format", "json");

    clientResource.get(function(representation) {
        var obj = representation.getObject();
        (...)
    }, MediaType.APPLICATION_JSONP);

In this case, the provided representation to the call is a JsonRepresentation and the response content can be reached through its getObject. Be aware that, when using JSONP, you can't use the header support of Restlet.