## I. Overview
- [[HTTP]] or **HyperText Transfer Protocol**, or the Web's application protocol, is the heart of the Web, which is defined in [[RFC1945]] and [[RFC2616]].
- [[HTTP]] is implemented into 2 programs: client and server, executing on different system, and communicate via exchanging [[HTTP]] messages.
- Normally, a Web page consists of objects, each of which is simply a file-such as an [[HTML]] file, a [[JPEG]] image, a video, ... that is addressable by a single [[URL]].
	- Most Web page consists of a base [[HTML]] file and several referenced objects.
	- Each object is associated with an [[URL]], that comprises of the `hostname` of the server that stores the objects and the object's `pathname`, e.g. `http://www.lvc.edu/math/prize.gif`
## II. Operation
- [[HTTP]] uses [[TCP]] as its underlying transport protocol (rather than running on top of [[UDP]]) for reliable communication, and uses the port `80`.
- The [[HTTP]] client (normally a web browser) first initiates the connection with the [[HTTP]] servers, by establishes the [[TCP]] connection with the server's socket.
	- Then, the client sends [[HTTP]] request message via this [[TCP]] socket and receives [[HTTP]] response messages from its socket interfaces
	![[Pasted image 20251214091206.png]]
- It is important to note that the server send requested files to clients without storing any state information about the client, which makes [[[HTTP]] a stateless protocol.
### 1. Persistent and Non-persistent HTTP
- During the implementation of the [[HTTP]], the client and server may communicate for an extended period of time, with the client making a series of requests and the server responding to each of the request.
	- Depending on the application, this communication can be made back-to-back, or periodically over a regular intervals, or intermittently.
	- Thus, the application developer must makes an important decisions, whether to start a new [[TCP]] connection after every `request/response` message, notice that the new establishment new closure of a [[TCP]] connection would be quite costly.
		- As the [[TCP]] connection establishment would require the `3-way handshakes`, which would cost at least 1.5 [[RTT]]
		- And the [[TCP]] connection closure would takes at least 2 [[RTT]].
- On new [[HTTP]] standard as the [[HTTP]]2, the connection is persistent, which means that it will reuse the same [[TCP]] connection for exchanging the messages, and this connection will only be closed if the timeout interval is met.
### 2. Cookies
- Even though, the [[HTTP]] is a connectionless protocol with stores no state of the connection, it is normally desirable to identify the users and stores users behaviors on the Website for further analysis, as well as providing more convenient features that enhance the user's experience.
![[Pasted image 20251214093825.png]]
- [[Cookies]] is used as and ID to identify different user's account on the backend web server, and for the first time that the user sign in to the website, the server will attach a [[Cookies]] to that users in [[HTTP]] message, and the local browser will store that [[Cookies]] along with the hostname of the server to the local database, so that the next time the user tries to access the website, the browser will send the [[HTTP]] requests with that [[Cookies]].
- [[Cookies]] is a controversial feature of modern website, as it can be considered as invasion of privacy as it tracks the action of user on that website and store it down, which can be leaked.
### 3. Web caching
- A [[Web Cache]] -  or also called a **proxy server**, is a network entity that satisfies [[HTTP]] requests on the behalf of the origin web server.
- The [[Web Cache]] has its own disk storage and keeps copies of recently requested objects in this storage, and a user's browser can be configured so that all of the user's [[HTTP]] requests are first directed to the [[Web Cache]]
	- When the browser request an [[HTTP]] object, it first makes the [[TCP]] connection to the [[Web Cache]] and send the [[HTTP]] request to the [[Web Cache]]
	- The [[Web Cache]] then checks to see if it stores the copy of the object requested locally
		- If it does, the [[Web Cache]] will returned the object to the browsers.
		- Else, the [[Web Cache]] then makes a [[TCP]] connection to the origin server, and send the [[HTTP]] request to that server.
			- When receives response from [[HTTP]] server, it will store the objects in it local database, before sending back the object to the browser.
- Typically, the [[Web Cache]] is purchased and installed by the local [[ISP]], and it really facilitate the internet's infrastructure as it enhance response time of the web browsing, as well as it reduce the load that need to makes to origin server for browsing, thus reduce the load on the internet network system.
- Through the use of the [[CDN]], [[Web Cache]] are increasingly playing an important role in the internet.