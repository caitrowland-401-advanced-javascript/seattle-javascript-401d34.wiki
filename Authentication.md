### User Modeling
* Information like passwords should be encrypted before it's every stored 
* User models that have sensitive data should never be sent to client applications
* Create a second Profile model to hold the data and strictly limit access to the Profile model 

### Cryptography
* Cryptography is the science which studies methods for encoding messages so that they can be read only by a person who knows the secret information required for decoding

### Hash Algorithms 
* A Cryptographic Hash Algorithm takes a piece of data and produces a hash that is deliberately difficult to reverse
* Often used for checking the integrity of data

### Cypher Algorithms 
* A Cryptographic Cypher Algorithm takes a piece of data and a key and produces encrypted data
* Later the encrypted data can be reversed into the original data by decrypting it using the same key

### Basic Authorization 
* Basic Authorization is a common method used to send a username and password in an HTTP request
* A Server can decode the Basic Authorization header to retrieve the username and password