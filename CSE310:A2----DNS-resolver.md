Almost everything on the Internet involves DNS resolution. If DNS is slow, the performance of an application is going to suffer.  

The resolver takes as input a query in a format given below. The resolver resolves this query by first contacting the root server, the toplevel domain, all the way until the authoritative name server.
The code produces an output file called “mydig_output.txt”, that contains the expected output for running the mydig program.

Two APIs are used to create a DNS request to each individual server. The first is a “make_query” In python the API is dns.message.make_query. The second is to actually send this query over UDP. In python, the API is dns.query.udp. The query  sent to each server is a “NS” query since you need to get the name server, until you get the
authoritative name server. 

Some cases will need additional resolution.     
For example, google.co.jp will often not resolve to an IP address in one pass.    
(DNS resolver is currently able to do that)    
 
The mydig tool takes the name of the domain to resolve as the input.     
EX:    
./mydig www.cnn.com ->

QUESTION SECTION:    
 www.cnn.com. IN A

 ANSWER SECTION:    
 www.cnn.com. 262 IN A 151.101.209.67

 Query time: 24 msec    
 WHEN: Fri Feb 2 10:26:27 2018    
 MSG SIZE rcvd: 84    
