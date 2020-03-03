### Event Queues
* All objects that emit events in NodeJS are instances of the EventEmmitter constructor
- Great way to handle controlling asynchronous events 
* Multiple “disconnected” services can communicate with one another using various protocols using proprietary APIs.
- Genrally done through central server (or Queue) which receives all inbound messages, scrubs the content, and then broadcasts those messages to connected subscribers

### OSI Model 
* Open Systems Interconnection Reference Model  
- 7 layer model 
  - 7: Application 
    * height level APIs such as HTTP, IMAP, POP, SSH
  - 6: Presentation
    * Data translating, including encryption, character, encoding, compression
  - 5: Session
    * manage a session through passing data back and fourth 
  - 4: Transport
    * Reliable transmission of data between points on network 
  - 3: Network
    * managing the network through address, routing, and traffic control 
  - 2: Data Link
    * reliable transmission of frames between two physical layer nodes
  - 1: Physical
    * transmission and reception of raw data steams over a physical medium 

- developer is usually responsible for goals of specific layer and communicating with the layer above and below 
- Not every computer network solution uses all seven layers, for example HTTP skips the Presentation and Session layers and lives directly on top of the Transport layer.

### Internet Protocol Suite 
* Conceptual model fro protocols used by the internet  (**TCP/IP**)
* Described using 4 layers 
  - Application 
    * provides high level data exchange for use in user application development 
  - Transport
    * provides process to process data exchange 
  - Internet 
    * Maintains computer addressing and identification and manages packet routing 
  - Link layer
    * Used to move packets between two different hosts 

**TCP**
* Transmission Control Protocol 
* Creates 2 way communication between two hosts
* use flow control to limit the rate a sender transfers data to guarantee reliable delivery