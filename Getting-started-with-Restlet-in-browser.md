## Importing Restlet in the web page

    <script type="text/javascript" src="/js/jsonparser/json-minified.js"></script> 
    <script type="text/javascript" src="/js/restlet/restlet-browser.js"></script> 

## Using Restlet to make requests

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
