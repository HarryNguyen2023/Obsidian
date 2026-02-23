## I. Overview
- End-point authentication is the process of 1 entity proving its identity to another entity over a computer network.
- Indeed, network elements such as routers and clients/servers processes that often have to authenticate each other, and done solely on the basis of messages and data exchanged as part of an authentication protocol.
- An authentication protocol would run before the 2 communicating parties run some other protocols, which first establishes the identities of the parties to each other's satisfaction; only after authentication do the parties get down to the work at hand.
## II. Operation
- In case of wanting to authenticate the user, we normally use password. However, exchanging password over the network may lead to the password being sniffed.
- Thus, we may want to encrypt the password using some methods such as [[Network Cryptography]] or [[MAC]]. However, even though they may solve the above problem, it still can be attacked using ==playback attack==.
- Thus the [[End-point Authentication]] authentication must solve 2 problems
	- ==Determine whether the end-point is alive==.
	- ==Determine whether the messages received ware a recorded playback of a previous authentication of the end-point==.
- The answer for the above question is quite simple, which utilizes the same method as the [[TCP]] 3-way handshake that using a random number called [[nonce]], that is used only once in the lifetime of the protocol.
	- The sender A send the message 'I am A' to B.
	- B chooses a [[nonce]], $R$, and sends it to A.
	- A encrypts the [[nonce]] using their secret [[Symmetric key]], and send the encrypted [[nonce]] back to B.
	- B receives and decrypts the message using the [[Symmetric key]], and if the decrypted [[nonce]] equal to the [[nonce]] it generates before, it can tell that
		- The other end-point is actually A since only A knows the secret key.
		- A was live since it can response the correct [[nonce]], which is **used only 1 in the lifetime of the protocol**.
![[Pasted image 20250608220538.png]]
