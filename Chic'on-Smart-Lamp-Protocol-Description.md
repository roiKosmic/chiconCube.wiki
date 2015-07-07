The protocol is a simple client/server protocol based on HTTP.
* Request are simple GET request to the chic'on application server
* Respone are HTTP response with JSON strings.  

To be allowed to speak with the required Chic'on server web service, you lamp will need to provide its Magic Number. The magic number is assigned by the server when you add the device to your account (send by mail).

## Requests type
### Config Request
This request is made by a chic'on lamp to retrieve its configuration (associated services, leg group assignment...). It must be done at least at boot time.  

             | Parameter name | Parameter value |
-------------|----------------|-----------------|
Magic number |     mn         |    \<string\>   |
config flag  |     cfg        |     null        |

Example:   
>GET hdwWS.php?mn=eadfsf75afefefs&cfg

### Run Service request
This request is made by a chic'on lamp to ask Chic'on server to run the service. It should be triggered when the service timer expired. Indeed a service is configured with a define run frequency/

             | Parameter name | Parameter value |
-------------|----------------|-----------------|
Magic number |     mn         |    \<string\>   |
service id   |     srv        |    \<integer\>  |

Example:   
>GET hdwWS.php?mn=eadfsf75afefefs&srv=3

### Led Group selected request
This request is made by a chic'on lamp to tell Chic'on server a Led Group has been selected. The server will inform the good service and run a specific function of the service.

             | Parameter name | Parameter value |
-------------|----------------|-----------------|
Magic number |     mn         |    \<string\>   |
led Group id |     led        |    \<integer\>  |

Example:   
>GET hdwWS.php?mn=eadfsf75afefefs&led=1

## Response type
### Error
In case of error server will send following JSON string:
* Key : "error" to indicate an error occured.
* Value: error description.    
Example:   
>{'error':'Bad arguments'}

### Config Response
Server will send the following JSON string to a config request:   
* Key : "srvconfig" to indicate its a config response.
* value : A table of all configured services.  

Service Table description, for each service:
* Key : "id"
* Value: Id of the service
* Key : "Led"
* Value: A table of led Group assign to this service
* Key : "freq"
* Value: Frequency in millisecond service should be run

Led Group Table description, for each Led Group:
* Key : "id"
* Value : Id of the Led Group
* Key : "type"
* Value : type of led within the service (LTYPE_BINARY |  LTYPE_TRICOLOR | LTYPE_FADDING | LTYPE_BLINKING | LTYPE_BRIGHTNESS)   
#define LTYPE_BINARY       1   
#define LTYPE_TRICOLOR     2   
#define LTYPE_FADDING      4   
#define LTYPE_BLINKING     8   
#define LTYPE_BRIGHTNESS   16   

Example:
>{"srvconfig":[{"id":49,"led":[{"id":1,"type":2}],"freq":300000},{"id":58,"led":[{"id":2,"type":4}],"freq":60000},{"id":60,"led":[{"id":3,"type":4}],"freq":120000}]}