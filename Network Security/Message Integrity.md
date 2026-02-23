## I. Overview
- Message integrity solves 2 problems
	- The message indeed originates from the correct sender.
	- The message is not tampered on its way to the receiver.
- It plays a very important role in networking system, for example, when the router using [[OSPF]] protocols to broadcast their link-state message to other router to build their forwarding table, if an intruder try to penetrate the network and send out bogus messages with incorrect link-state information, it may cause all the routers in the network to build an completely mistaken forwarding table => Fail to create any network connection.
## II. Cryptographic hashing function
- The cryptographic hash function must have 2 following properties
	- It must generates a fixed-sized string output $H(m)$.
	- It is computationally infeasible to find any 2 different messages x and y such as $H(x) = H(y)$.
- One very common hashing function is 128-bit hashing function [[MD5]], which consists of 5 steps
	- Padding: adding a one followed by enough zeros so that the length of the message satisfies certain conditions
	- Appending: appending a 64-bit representation of the message length before padding.
	- Initialization of an accumulator
	- Looping step in which the message's 16-word blocks are processed in 4 rounds.
- However, with the progress of computational equipment, [[MD5]] with 128-bit hashing function is not considered to be enough safe, nowadays. Thus, it is being replaced by the Secure Hashing Function (SHA) family including [[SHA-1]], [[SHA-256]], ...
## III. Message Authentication Code
- Similar to the problem of confidentiality in [[Network Cryptography]], the [[Message Integrity]] also requires a shared secret key, or string of bits called [[authentication key]], which can be performed as follow
	- Sender create a message $m$, concatenates the secret key $s$ with $m$ to create $m+s$ and calculate the hashing function $H(m+s)$ using like [[MD5]] or [[SHA-256]], which will be called the ==Message Authentication Code== ([[MAC]]).
	- The sender then append [[MAC]] to the message $m$, creating an extended message $(m, H(m+s))$ and sends the extended message to the receiver.
	- The receiver receives the extended message $(m,h)$, knowing the shared secret key $s$, will calculate the [[MAC]] $H(m+s)$ and if $H(m+s)=h$, the message is fine.
![[Pasted image 20250608162629.png]]
- A nice feature of [[MAC]] is that it does not require an encryption algorithm such as the [[Symmetric key]] or [[Public key]] algorithm in [[Network Cryptography]]. Indeed, in many applications, including the link-state routing algorithm [[OSPF]], communicating entities are only concerned with [[Message Integrity]] and are not concerned with message confidentiality.
- Then, there is an important issue, how do we distribute the shared secret key to the communicating entities. In the [[OSPF]] case, there can be 2 ways
	- The administrator directly configure it manually on each router.
	- The router use the [[Public key]] algorithm to encrypt the key and send it to all router in the network.
## IV. Digital signature
- A [[Digital Signature]] is a cryptographic technique to verify that you are the owner or creator of a document, or to signify one's agreement with a document's content.
- The digital signature comprise of the [[Public key]] algorithm and the hashing function cryptography.
	- The sender first puts the original long message $m$ through a hashing function.
	- Then the sender digitally signs the resulting hash with his private key $Kb(-)(m)$ and concatenates it to the original text before sending the content to the receiver.
	- The receiver the apply the sender's [[Public key]] to the message to obtain the hashing result.
	- And then apply the hash function to the plaintext message to obtain the second hashing result.
	- If the 2 hashing results match, the receiver can be sure about the integrity and the author of the message.
	![[Pasted image 20250608165246.png]]
## V. Public key certification
- An important application of [[Digital Signature]] is [[Public Key Certification]], that is, certifying that a public key belongs to a specific entity, and used in many popular secure networking protocols such as [[IPsec]] and [[SSL]].
- The [[Public Key Certification]] arises since there is the situation that the intruder can send out a public key and pretend that public key is from an legitimate entity. Thus, we need a way to verify if that public key indeed belongs to the entity that it claims to be.
- The binding of the [[Public key]] to a particular entity is done by a Certification Authority ([[CA]]), whose job is to validate identities and issue certificates.
	- A [[CA]] verifies that an entity (a person, a router and so on) is who it claims to be and there are no mandated procedures for how certification is done. When dealing with a [[CA]], one must trust the [[CA]] to have performed a suitably rigorous identity verification.
	![[Pasted image 20250608170526.png]]
	- Once the [[CA]] verifies the identity of the entity, it creates a certificate that binds the [[Public key]] of the entity to the identity, which contains the [[Public key]] and globally unique identifying information about the owner of the [[Public key]], and all digitally signed by the [[CA]].
	- The receiver may use the [[CA]]'s [[Public key]] to check the validity of sender certificate and extract the sender's [[Public key]].
- Both the International Telecommunication Union (ITU) and IETF have developed standards for [[CA]]s, for example the [[ITU X.509]] or [[RFC1422]].
![[Pasted image 20250608171001.png]]
