### OAUTH2.0
* An open standard for access delegation
* OAuth serves as a way to give users the ability to grant application access to services, without giving the application their password

### How does OAuth work?
* Through a series of 'handshakes' between a client and server 
1. Application spawns the “Login Using xxx” window, asking for specific permissions
2. User Agrees to allow this to happen
3. Remote service (i.e. Google) contacts the application with a one-time-use Code
4. The application calls back to a special address on the remote service to exchange that Code for a Token
5. Once the token has been granted, the application will then be able to contact the remote service, using that Token to access information on behalf of the user
* The token is the user

### Access Code
* First the client needs to grant the application permission using an <a> tag
* The <a> tag should pass information through ah query string to the server 

### Access Token 
* If the users grants access to the application, the authorization server will redirect to a provided redirect URI callback with a “code”.
* Once you have this code, you can exchange it for an access token by making a POST request to the authorization server and provide info
