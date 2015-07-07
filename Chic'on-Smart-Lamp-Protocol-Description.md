The protocol is a simple client/server protocol based on HTTP.
* Request are simple GET request to the chic'on application server
* Respone are HTTP response with JSON strings.

## Requests type
### Config Request
This request is made by a chic'on lamp to retrieve its configuration (associated services, leg group assignment...). It must be done at least at boot time.  

             | Parameter name | Parameter value |
-------------|----------------|-----------------|
Magic number |     mn         |    \<string\>   |
-------------|----------------|-----------------|
config flag  |     cfg        |     null        |

Example:   
>GET hdwWS.php?mn=eadfsf75afefefs&cfg


A chic'on Lamp should work as this:
1. Request config
1. Process config
1. Run Service (if needed)
1. Process Service (if needed)
1. Process led values