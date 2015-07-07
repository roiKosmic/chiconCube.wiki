The protocol is a simple client/server protocol based on HTTP.
* Request are simple GET request to the chic'on application server
* Respone are HTTP response with JSON strings.  

To be allowed to speak with the required Chic'on server web service, you lamp will need to provide its Magic Number. The magic number is assigned by the server when you add the device to your account (send by mail).

## 1. Requests type
### 1.1 Config Request
This request is made by a chic'on lamp to retrieve its configuration (associated services, leg group assignment...). It must be done at least at boot time.  

             | Parameter name | Parameter value |
-------------|----------------|-----------------|
Magic number |     mn         |    \<string\>   |
config flag  |     cfg        |     null        |

Example:   
>GET hdwWS.php?mn=eadfsf75afefefs&cfg

### 1.2 Run Service request
This request is made by a chic'on lamp to ask Chic'on server to run the service. It should be triggered when the service timer expired. Indeed a service is configured with a define run frequency/

             | Parameter name | Parameter value |
-------------|----------------|-----------------|
Magic number |     mn         |    \<string\>   |
service id   |     srv        |    \<integer\>  |

Example:   
>GET hdwWS.php?mn=eadfsf75afefefs&srv=3

### 1.3 Led Group selected request
This request is made by a chic'on lamp to tell Chic'on server a Led Group has been selected. The server will inform the good service and run a specific function of the service.

             | Parameter name | Parameter value |
-------------|----------------|-----------------|
Magic number |     mn         |    \<string\>   |
led Group id |     led        |    \<integer\>  |

Example:   
>GET hdwWS.php?mn=eadfsf75afefefs&led=1

## 2. Response type
### 2.1 Error
In case of error server will send following JSON string:
* Key : "error" to indicate an error occured.
* Value: error description.    
Example:   
>{'error':'Bad arguments'}

### 2.2 Config Response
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

### 2.3 Run Service response
Server will send following JSON string to a run Service request:
* Key : "srvset" to tell its a Run Service response
* Value: service response object

Service response object description
* Key : "id"
* Value: Id of the service concerned by this response
* Key: "led"
* Value: A table of led Group value object 

Led Group Value object description
* Key : "id"
* Value: Id of the led Group/
* Key : "Value"
* Value : An table of maximum 3 integer telling how the led Group should react. Depending on the Led Group service type, the value will be interpreted differently.
Look at [Led Group values](#led-group-values) section for more information  
  
Example  
>{"srvset":{"id":60,"led":[{"id":3,"value":[1000]}]}}

### 2.4 Led Group selected response
When a Led Group selected request is sent, the server will send back a run service response with a service response object whose selected Led Group is assigned to. So please refer to the previous section.

## 3. Led Group values

### 3.1 LTYPE_BINARY Led Group
If a service is configured to have a LTYPE_BINARY led group, the value table is a single integer. 
* 0 : The led Group is turned off.
* 1 : The led Group is turned on

### 3.2 LTYPE_TRICOLOR Led Group
If a service is configured to have a LTYPE_TRICOLOR led group, the value table is a single integer.
* 0 : The led Group is turned off.
* 1 : The Led Group lights in Green
* 2 : The Led Group lights in Orange
* 3 : The Led Group lights in Red

### 3.3 LTYPE_BLINKING Led Group
If a service is configured to have a LTYPE_BLINKING led group, the value table is a single integer. 
* Integer value represents the blinking frequency in millisecond. A value of 1000 will turn on/off the led Group every second.

### 3.4 LTYPE_BRIGHTNESS Led Group
If a service is configured to have a LTYPE_BRIGHTNESS led group, the value table is a single integer.
* Integer value is between 0 (Led Group turned off) and 255 (Led Group max brightness)

### 3.5 LTYPE_BRIGHTNESS Led Group
If a service is configured to have a LTYPE_BRIGHTNESS led group, the value table is three integer.
* First Integer (0...255) : Red Value
* Second Integer (0...255) : Green Value
* Third Integer (0...255) : Blue Value

