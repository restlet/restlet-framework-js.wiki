## Importing Restlet in the web page

    <script type="text/javascript" src="/js/jsonparser/json-minified.js"></script> 
    <script type="text/javascript" src="/js/restlet/restlet-browser.js"></script> 

## Using Restlet to make requests

Executing a simple GET request and getting the result content as String.

    var clientResource = new ClientResource("/contact/1");
    clientResource.get(function(representation) {
        var content = representation.getText();
        (...)
    });

Executing a simple GET request and getting the result content as object.

    var clientResource = new ClientResource("/contact/1");
    clientResource.get(function(representation) {
        var jsonRepresentation = new JsonRepresentation(representation);
        var obj = jsonRepresentation.getObject();
        (...)
    });

Content negociation

    var clientResource = new ClientResource("/contact/1");
    clientResource.get(function(representation) {
        var content = representation.getText();
        (...)
    }, MediaType.APPLICATION_JSON);

