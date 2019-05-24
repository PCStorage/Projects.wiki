The Address book service is a client-server application. A client sends a query message to the server containing an email address. The server responds to the client with a message that contains the full name which corresponds to the email address.

The server runs on a known IP address and listens on a well-known port number for client requests. When a request comes in,
the server looks in a database to find the full name which corresponds to the email address and sends the full name to the requesting client.

The following messages format is used for query and response:    
     Message Type (1 byte)     “Q” for queries, and “R” for responses.    
     Length String (1 byte)    
     Question/Response (<255 bytes)    

EX:    
type = Q, length = 14, packet = john(at)gmail.com ->    
type = R, length = 14, packet = John Doe