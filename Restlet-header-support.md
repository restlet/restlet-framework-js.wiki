You can find here which headers are currently supported by the Restlet JS editions for both request and response.

## Request headers

### Accept (browser: yes) - by default \*/\*

Using the ClientInfo class:

    var clientInfo = request.getClientInfo();
    clientInfo.getAcceptedMediaTypes().push(MediaType.APPLICATION_JSON);

Using the ClientResource class:

    var clientResource = new ClientResource(uri);
    clientResource.get(MediaType.APPLICATION_JSON);

For the browser edition, if nothing is specified, the default accepted media types of the browser are used.

### HEADER_ACCEPT_CHARSET

Using the ClientInfo class:

    var clientInfo = request.getClientInfo();
    clientInfo.clientInfo.getAcceptedCharsets().push(Charset.UTF_8);

### HEADER_ACCEPT_ENCODING

### HEADER_ACCEPT_LANGUAGE

### HEADER_FROM

### HEADER_HOST (not supported yet)

### HEADER_IF_MATCH (browser: yes)

    var conditions = clientResource.getRequest().getConditions();
    conditions.getMatch().push("match");

### HEADER_IF_NONE_MATCH (browser: yes)

    var conditions = clientResource.getRequest().getConditions();
    conditions.getNoneMatch().push("nonematch");

### HEADER_IF_MODIFIED_SINCE (browser: yes)

    var conditions = clientResource.getRequest().getConditions();
    conditions.setModifiedSince(new Date());

### HEADER_IF_RANGE (browser: yes)

    var conditions = clientResource.getRequest().getConditions();
    conditions.setRangeTag(new Tag("range"));

### HEADER_IF_UNMODIFIED_SINCE (browser: yes)

    var conditions = clientResource.getRequest().getConditions();
    conditions.setUnmodifiedSince(new Date());

### HEADER_MAX_FORWARDS (not supported yet)

### HEADER_RANGE (browser: yes)

    var clientResource = new ClientResource(...);
    clientResource.getRequest().setRanges([new Range(10, 30), new Range(11, 31)]);

or 

    var clientResource = new ClientResource(...);
    clientResource.getRequest().getRanges().push(new Range(10, 30));
    clientResource.getRequest().getRanges().push(new Range(11, 31));

### HEADER_REFERRER

### HEADER_USER_AGENT

### HEADER_COOKIE (not supported yet)

The use of this header isn't well supported by XMLHttpObject. See the following links:<br/>
- http://support.microsoft.com/kb/234486/fr

    var clientResource = new ClientResource(...);
    clientResource.getRequest().getCookies().add(new Cookie("Name", "Value"));

### HEADER_AUTHORIZATION (not supported yet)

### Custom headers (browser: supported)

Using the ClientResource or Request class through request attributes:

    var additionalHeaders = clientResource.getRequestAttributes()[HeaderConstants.ATTRIBUTE_HEADERS];
    if (additionalHeaders==null) {
        additionalHeaders = new Series();
        clientResource.getRequestAttributes()[HeaderConstants.ATTRIBUTE_HEADERS] = additionalHeaders;
    }
    additionalHeaders.set("MyHeader", "MyValue");

### HEADER_PROXY_AUTHORIZATION (not supported yet)

## Request entity headers

### HEADER_CONTENT_LENGTH (browser: yes)

### HEADER_CONTENT_ENCODING (browser: yes)

### HEADER_CONTENT_LANGUAGE (browser: yes)

### HEADER_CONTENT_LOCATION (browser: yes)

### HEADER_CONTENT_RANGE (browser: yes)

    var jsonRepresentation = new JsonRepresentation(obj);
    jsonRepresentation.setRange(new Range(10, 30));

### HEADER_CONTENT_TYPE (browser: yes)

### HEADER_EXPIRES (browser: yes)

### HEADER_LAST_MODIFIED (browser: yes)

### HEADER_ETAG (browser: yes)

    var jsonRepresentation = new JsonRepresentation(obj);
    jsonRepresentation.setTag(new Tag("TAG"));

### HEADER_CONTENT_DISPOSITION (browser: yes)

## Request general headers

### HEADER_CACHE_CONTROL (browser: not supported yet)

### HEADER_VIA (browser: not supported yet)

### HEADER_WARNING (browser: not supported yet)


## Response headers