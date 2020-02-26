### Bearer Authentication
* Rather than continually sending username+password over the internet, or undergoing the long OAuth process, we are able to use a secondary authentication method called “Bearer Token”
* Bearer Tokens are encoded JSON objects that contain enough info for the server to assert that any client request that present a valid token must have originated from a client that has previously authenticated themselves using either Basic or OAuth. 
* Once the server receives the bearer token, it can decode it and loo up the appropriate account 

### JSON Web Tokens 
* JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties (servers, clients, etc) as a JSON object
* Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties
* When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

### When should you use JSON Web Tokens?
* Authorization - most common scenario, single sign on
* Information Exchange 