## I. Overview
- It is possible to provide security services in any of the top 4 layers of the Internet protocol stack, and when the security method is implemented at a lower layer, all of the above layers will enjoy the security service of that lower protocol.
- However, we never only apply the security service to only 1 layer in the network protocol stack. since
	- ==The security service at the network layer can offer blanket coverage by encrypting all the data in the datagrams, but can not provides user-level security==.
	- ==It is generally easier to deploy new Internet services, including security services at the higher layers of the protocol stack==.
## II. Securing protocol layers
### 1. Application layer
- A typical application of the Application layer of the network protocol stack is absolutely the [[E-mail]], which requires the strictest security level to protect private conversations.
- Thus, the [[E-mail]] must requires many aspects of the [[Network Cryptography]] including the confidentiality, [[Message Integrity]], [[End-point Authentication]] to protect the communication of billions of people everyday.
![[Pasted image 20250609212031.png]]
- Nowadays, most of the [[E-mail]] system ensure the security by combining encryption method as follow
	- To ensure the [[Message Integrity]] of the [[E-mail]], the sender first hash the original plaintext using some hashing algorithm such as [[MD5]] or [[SHA-256]], and digitally signed the hashing result using his private key in the [[Public key]] algorithm.
	- The [[Digital Signature]] is then concatenate with the plaintext, and consider as another message, which to ensure the message confidentiality, must be encrypted again using the [[Symmetric key]] algorithm, while the secret shared key, will also be encrypted by the [[Public key]] algorithm too.
	- It is then combined before being transmitted to the receiver, who will respectively apply the opposite sequence to decrypt the message.
	- The only hole in the above encryption scenario is how to distribute the public key in a reliable way, which as we learnt my be solved by the [[Public Key Certification]] by [[CA]].
- Nowadays, one of the most common [[E-mail]] encryption method is **Pretty Good Privacy** [[PGP]], which rely on the users to perform [[Public Key Certification]] via a web of trust, not belonging to any federal entity.
### 2. Securing TCP connection: SSL
- The enhanced security version of [[TCP]] is commonly known as ==Secure Sockets Layer== ([[SSL]]), and the slightly modified of [[SSL]] version 3 is called ==Transport Layer Security== ([[TLS]]) has been standardized by IETF [[RFC4346]].
- [[SSL]] was originally developed by Netscape, a unicorn in the late 90s and the early 2000s, and has enjoyed broad deployment since then.
- [[SSL]] is supported by all popular Web browsers and Web servers, including ==Gmail, Amaxon, Ebay, ...==, and we can identify if the [[SSL]] is being used by the browser ==when the URL begins with https rather than http==).
- [[SSL]] provides a simple [[API]] with [[socket]]s, which is similar and analogous to the [[TCP]]'s [[API]], in which any application can includes the [[SSL]] libraries when implementing SSL.
![[Pasted image 20250609221322.png]]
- The operation of the [[SSL]] technique consists of 4 phases
	- Handshake
	- Key derivation
	- Data transfer
	- Connection termination
#### a. Handshake & Key derivation
![[Pasted image 20250609222255.png]]
- During the handshake phase, both side of the communication must establish the [[TCP]] connection, verify then other [[End-point Authentication]], and share the master secret key to generate all the [[Symmetric key]]s they need for the [[SSL]] session.
- Besides, SSL also requires both sides must negotiate the usage of the cryptographic method without any mandating on any specific algorithm.
	- After establishing the [[TCP]] connection, the client sends a list of cryptographic algorithms it supports, along with a client [[nonce]], used to prevent ==connection replay attack==, while the sequence number of [[TCP]] can only used to prevent ==segment replay attack==.
	- From the list, the servers will choose a [[Symmetric key]] algorithm (for example, [[AES]]), a [[Public key]] algorithm (for example, [[RSA]]), and a [[MAC]] algorithm, and then send back its choices to the client, as well as a [[Public Key Certification]] and a server's [[nonce]].
	- The client verify the [[Public Key Certification]] by the [[CA]], and extract the server's [[Public key]], to generate the ==Pre-Master secret== (PMS), encrypts the PMS with the server's public key, and send the encrypted PMS to the server.
	- Using the same ==key derivation== function (specified by the [[SSL]] standard), both the client and the server independently compute the ==[[Master Secret]] (MS)== from the PMS and [[nonce]]s, which is then sliced up into 2 encryption keys and 2 [[MAC]] keys. Furthermore, when the chosen [[Symmetric key]] cipher employs CBC (such as [[3DES]] or [[AES]]), 2 initialization vectors one of each side of the connection, are also obtained from the MS.
	- The client send a [[MAC]] of all the handshake messages
	- The server sends a [[MAC]] of all the handshake messages, which the last 2 steps used to protect the handshake from tampering, from any intruder try to make the connection select the weaker algorithm during the ==handshake== phase.
#### b. Data transfer
- Since we can not wait for the whole [[TCP]] stream to complete before sending the [[MAC]], [[SSL]] breaks the data stream into [[SSL]] records, which is then appended [[MAC]] for [[Message Integrity]] checking and then encrypt the record + [[MAC]].
- The packet format of an [[SSL]] record has 3 first fields not encrypted
![[Pasted image 20250609224129.png]]
- To transfer data over [[SSL]], sender must
	- **Put the record data along with the key $Mb$ and the sequence number** into a hash function to generate [[MAC]], to prevent ==man-in-middle attack== in case of known sequence number.
	- Encrypt the package record + [[MAC]] using the encryption key $Eb$.
	- Passed the records to the [[TCP]] layer for transmission.
#### c. Connection closure
- The connection closure of [[SSL]] requires a whole type of packet, by changing the ==Type== field above, instead of sending only the [[TCP]] FIN segment, to prevent any intruder from destroying the incomplete socket communication.
### 3. Network layer: IPsec & VPN
- The IP security protocol or [[IPsec]], provides security at the network layer, which secures IP datagrams between any 2 network-layer entities such as hosts and routers.
- Due to the expansion of the Internet services, many organization may want to create their private network that can connect between multiple different geographical regions using the public Internet to reduce the cost of maintaining their own physical private network. This Internet service is called ==Virtual Private Network== ([[VPN]])
- Then, it leads to the issue of security when IP datagrams is transmitted over the public Internet
![[Pasted image 20250610221954.png]]
#### a. AH & ESP protocols
- [[IPsec]] is a very complex protocol which is defined in dozen of RFCs, in which the 2 main document are [[RFC6071]] and [[RFC4301]].
- In the [[IPsec]] protocol suite, there are 2 principal protocols: Authentication Header (AH) and **Encapsulation Security Payload** ([[ESP]]). However, since the AH provides only [[End-point Authentication]] and [[Message Integrity]], while [[ESP]] also supports the ==confidentiality==, it is used more widely over [[VPN]] service than AH.
#### b. Security Associations
- Similar to the logical connection of the [[socket]]s in transport layer, [[IPsec]] also requires network entities to create network-layer logical connection called ==Security Association== ([[SA]]), which is a simplex logical connection, ==unidirectional from source to destination==.
- Thus, if 2 entities want to send secure datagrams to each other, then 2 [[SA]]s need to be established, one in each direction.
![[Pasted image 20250610223030.png]]
- Each [[SA]] connection information is maintained on each network-layer entity using the Security Association Database (==SAD==), which includes the following data
	- A 32-bit ID for the [[SA]] called ==Security Parameter Index== (SPI)
	- The origin interface of the [[SA]] and the destination interface of the [[SA]], or the IP address of 2 routers interface at 2 sides of the [[SA]].
	- The type of encryption to be used (for example [[AES]]).
	- The encryption secret key.
	- The type of [[Message Integrity]] check (for example [[MAC]] with [[SHA-256]])
	- The authentication key.
#### c. IPsec datagram
- [[IPsec]] has  2 different packet forms called tunnel mode and transport mode, but since tunnel mode is more appropriate for [[VPN]], it is used more widely than transport mode.
![[Pasted image 20250610224703.png]]
- When we want to send an IP datagram over [[IPsec]], we must follow the next steps
	- Appends to the back of the original IPv4 datagram an [[ESP]] trailer field, including
		- Padding: the zeros bytes padding to ensure the proper function of [[Symmetric key]] algorithm such as [[AES]], which divides message into fixed-size blocks.
		- Pad length: Length of the padding bytes.
		- Next Header: [[TCP]], [[UDP]], ...
	- Encrypts the result using the [[Symmetric key]] algorithm and the key specified by the ==SAD==.
	- Appends to the front of this encrypted quantity a field called [[ESP]] header, which includes the SPI and the sequence number to prevent ==replay-attack==, and the resulting packet is called ==enchilada==.
	- Create an authentication [[MAC]] over the whole ==enchilada== using the hashing protocols and the key specified in the SAD.
	- Appends the [[MAC]] to the back of the ==enchilada== forming the payload.
	- Create a new IP header with the classic IPv4 header fields, in which the source IP and destination IP are replaced by the IP addressed of the router interfaces that face to the CE, and ==the protocol number is set to 50==.
- The packet become oblivious when forwarded by routers in the public Internet, as normal IPv4 datagrams.
- Conversely, at the receiver router connected to destination CE, whose IP address is the destination of the IPv4 datagram, when it snoops the [[IPsec]] packet to CPU, it looks at the protocol number and try to process the [[IPsec]] header by the following steps
	- Use the SPI to determine the [[SA]].
	- Calculate the [[MAC]] of the whole ==enchilada== to ensure the [[Message Integrity]].
	- Check the sequence number if it is correct order.
	- Decrypts the encrypted unit using the decryption algorithm and the key associated with the [[SA]]
	- Remove the padding and extract the original vanilla IP datagram.
	- Forward the original datagram to the customer.
- Along with the SAD, the [[IPsec]] also maintains a data structure called the ==Security Policy Database== (SPD), which indicates what types of datagrams (as the function of the source IP, destination IP and protocol type) are to be processed by [[IPsec]], and which [[SA]] should be used when we receive the [[IPsec]] datagram.
- By combining the [[Symmetric key]] algorithm, the [[MAC]] and the sequence number respectively, the [[IPsec]] provides us the security services of confidentiality, [[Message Integrity]], and [[End-point Authentication]], as well as protect the connection against ==replay-attack==.
#### 4. IKE: Key Management in IPsec
- For large [[VPN]], we can not manually configure the information of the SADs of the endpoints, so we must require an autonomous mechanism for distribution of information when creating [[SA]]s.
- [[IKE]] has some similarities with the handshake phase of the [[SSL]], in which each [[IPsec]] entity has its own certificate, including the entity's public key that has been verified by the [[CA]].
- It provides the way to exchange certificates, negotiate authentication, and encryption algorithm and securely exchange key material for creating session keys in the [[IPsec]]'s [[SA]].
- [[IKE]] includes 2 phases
	- Phase 1: 2 sides use the [[Diffie-Hellman]] to create a bi-directional [[IKE]] [[SA]] (different from the [[IPsec]] [[SA]]), and during the first message-pair exchange, keys are established for encryption and authentication for the [[IKE]] [[SA]].
		- It also establishes the [[Master Secret]] that used to compute the [[IPsec]] [[SA]] keys later in the second phase.
	- Phase 2: both side reveal their identity to each other by signing their messages to create [[Digital Signature]], which are not revealed to the passive sniffer, since the messages are sent over the secured [[IKE]] [[SA]] channel.
		- Then, 2 sides negotiate the [[IPsec]] encryption and authentication algorithms to be employed in the [[IPsec]] [[SA]].
- Since the phase 1 of the [[IKE]] [[SA]] does not require to use the [[Public key]] algorithm, which is considered to be computationally expensive, [[IKE]] can generate a large number of [[SA]]s between the 2 [[IPsec]] entities with relatively little computational cost.
### 4. Data-link layer: Securing wireless LANs
- Security is absolutely an essential concern in [[Wireless Network]], where radio waves carrying frames can propagate far beyond the building containing the wireless base station and hosts.
- However, the original security standard of the [[802.11]], or the ==Wired Equivalent Privacy== (WEP) is considered to contain numerous of security flaws, which is then updated by a more secured standard in 2004.
#### a. WEP
- The [[WEP]] protocol was designed in 1999 to provide authentication and data encryption between host and a wireless access point ([[AP]] ), using a [[Symmetric key]] algorithm approach.
- This standard doesn't specify the key management algorithm such as the [[IKE]] of [[IPsec]], so it assumes that the host and the wireless [[AP]] have somehow agreed on the key via an out-of-band method.
- The authentication is performed in [[WEP]] as follow
	- The wireless host requests authentication by an [[AP]]
	- The [[AP]] responds to the request by a 128-byte [[nonce]] value.
	- The wireless host encrypts the [[nonce]] using the shared [[Symmetric key]].
	- The [[AP]] decrypts the host-encrypted [[nonce]], and if it matches the original value sent to the host, then the authentication procedure is complete.
- However, the actual encryption algorithm of the [[WEP]] does not totally rely on the 40-bit shared [[Symmetric key]], but it also combine that with an 24-bit [[Initialization Vector]] that changes from 1 frame to the next. After all, the 64-bit key is used for the [[RC4]] [[stream cipher]] algorithm.
- ==However, since we only have 24-bit for the [[Initialization Vector]], we may run of of this key after only a few seconds, suppose that 1Kbyte frame with data rate of 11 Mbps, and this can lead to the intruder able to detect the same [[Initialization Vector]] since it is not encrypted, and then decrypt the whole message==.
- Besides, the attacker can also alter the content of the message, and then recompute the [[CRC]] for the altered message and the receiver may still accept and process the message
	=> We need a more secure security protocol for [[802.11]].
#### b. IEEE 802.11i
- The [[IEEE 802.11i]] standard reserve the authentication task to the authentication server, instead of relying on the [[AP]], which allows to centralize the sensitive [[End-point Authentication]] decision, and reduce the complication as well as the cost of the [[AP]].
![[Pasted image 20250612230502.png]]
- The operation of the [[IEEE 802.11i]] consists of 4 phases
	- ==Discovery==: 
		- [[AP]] advertises its presence and the forms of authentication and encryption that can be provided to the wireless hosts.
		- Wireless hosts then request the specific forms of authentication and encryption it desires.
	- Mutual authentication and [[Master Secret]] key (==MK==) generation
		- The authentication process happens between the wireless host and the authentication server, while the [[AP]] plays the role of the transit node.
		- The Extensible Authentication Protocol ([[EAP]]) defined in [[RFC3748]], specifies the formats used in a simple request/response mode of interaction between the client and the authentication server, which is then encapsulated by the [[EAPoL]] ([[EAP]] over LAN) and sent over the [[802.11]] wireless link.
		![[Pasted image 20250612231724.png]]
		- The [[EAP]] messages are decapsulated at the [[AP]] and then re-encapsulated using the [[RADIUS]] or [[DIAMETER]] protocol for transmission over [[UDP]]/IP to the authentication server.
		- Then, the authentication server uses the EAP-TLS scheme, which including the [[Public key]] algorithm and the [[nonce]] to mutually authenticate each other and derive the [[Master Secret]] key that is known to both sides.
	- Pairwise Master Key (==PMK==) generation
		- The PMK is then generated from the MK, and the authentication server sends the PMK to the [[AP]], and now the client and the [[AP]] now have the shared key (which ==detailly specified the key exchange process==, compared to the [[WEP]])
	- Temporal Key (TK) generation
		- From the ==PMK==, both the client and the [[AP]] generate the TK for link-level encryption of data sent over the wireless link to an arbitrary remote host.