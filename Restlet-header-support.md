You can find here which headers are currently supported by the Restlet JS editions for both request and response.

## Request

### Accept (browser: yes) - by default */*

Using the ClientInfo class:

    var clientInfo = request.getClientInfo();
    clientInfo.clientInfo.getAcceptedMediaTypes().push(MediaType.APPLICATION_JSON);

Using the ClientResource class:

    var clientResource = new ClientResource(uri);
    clientResource.get(MediaType.APPLICATION_JSON);

For the browser edition, if nothing is specified, the default accepted media types of the browser are used.

## Response