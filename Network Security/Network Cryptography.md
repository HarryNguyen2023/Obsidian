## I. Overview
- A secure communication consists of the following desirable properties
	- ==Confidentiality==: Only the sender and the receiver can understand the content of the message by using some encrypted method.
	- [[Message Integrity]]: message during transmission is not altered.
	- [[End-point Authentication]]: Both the sender and receiver must be able to confirm the identity of the other party involved in the communication
	- ==Operational security==: [[Firewall]] and intrusion detection
![[Pasted image 20250602205641.png]]
- The communication can be attacked by intruder performing
	- Eavesdropping: sniffing and recording control and data messages on the channel.
	- Modification, insertion or deletion of messages or message content.
- Thus, without appropriate countermeasure, communication must face the risks of snooping on communication, impersonating another entity, hijacking an ongoing session, denying service to legitimate network users by overloading system resources and so on.
## II. Cryptography methods
- Cryptographic techniques allow a sender to disguise data so that an intruder can gain no information from the intercepted data
- However, it must be also convenient for the receiver to recover the original data from the disguised data.
- There are 2 main types of cryptographic methods
	- [[Symmetric key]]: Each side of the communication shares the same and secret encrypted key.
	- [[Public key]]: Each side of the communication holds 2 keys
		- 1 public key that is shared among all sides
		- 1 private key that is secret to only that side
### 1. Symmetric key cryptography
#### a. Historical algorithms
- All cryptographic algorithms involve substituting 1 thing for another, such as taking a piece of plaintext and then computing and substituting the appropriate ciphertext to create the encrypted message.
- The oldest cryptographic method must be the ==Ceasar cipher== invented by general ==Julius Ceasar== of the Roman, by taking each letter in the plaintext message and substituting the letter that is ==k== letters later in the alphabet.
- An improvement of the ==Ceasar cipher== is the ==Monoalphabetic cipher==, which rather substitute each letter with a unique letter than substituting according to a regular pattern 
	=> There are 26! possible pairings of letters rather than 25 possible pairings of the ==Ceasar cipher==, which would in theory requires to much work to break the encryption algorithm, and decoding the message. ==However, by statistical analysis of the plaintext language, and knowing tat particular 2-or-3-letter occurrences of letter appear quite often together make it relatively easy to break this code==.
![[Pasted image 20250602212542.png]]
- 500 years ago, the improving on ==Monoalphabetic cipher==, known as ==Polyalphabetic encryption== has been invented, which use multiple ==Monoalphabetic cipher== in a hierarchical order.
![[Pasted image 20250602213245.png]]
#### b. Modern algorithms
- Nowadays, there are 2 broad classes of symmetric encryption technique
	- ==Stream cipher==: used for wireless [[LAN]].
	- ==Block cipher==: used in many secure Internet protocols, including [[PGP]], [[SSL]], and [[IPsec]]
- In block cipher, the message to be encrypted is processed in blocks of k-bit, and each block is encrypted independently, each of which use 1-to-1 mapping to map the k-bit block of plaintext into a k-bit block of ciphertext.
![[Pasted image 20250602214346.png]]
- In order to prevent attacker from using brute-force algorithm to break the encryption, the k value must be large. ==However, this poses another problem that we must hold a table with $2^k$ input values, and when they want to change the key, they also must update the whole table, which is an infeasible task==.
	- Thus, block ciphers typically use functions that simulate randomly permuted table, by breaking the k-bit blocks into smaller chunks, each is processed by a smaller and more capable table, and by scrambled the positions of bits in the blocks, we can ensure that each input bit affect most of the final output bits.
	- There are many popular block ciphers such as [[DES]], 3DES, and [[AES]], each of which uses functions, rather than predetermined tables, and use a string of bits for the keys. ==Currently, [[AES]] is the mode widely used symmetric-key cryptography==.
![[Pasted image 20250602215322.png]]
- Nevertheless, another pop-up problem is that by simply chopping up the long message into k-bit blocks and independently encrypting each block, some of the ciphertext block may look similar and allow the attacker to guess the plaintext when it sees identical ciphertext blocks.
	- To solve this problem, we use a key of $Ks$ for the algorithm to create a random k-bit number for the block by calculating $c(i)=Ks(m(i) \oplus r(i))$
	- This is applied in the reality by ==Cipher Block Chaining, whose basic idea is send only 1 random value along with the first message, and then have the sender and receiver use the computed coded blocks in place of the subsequent random number==.
		- Before encrypting a stream of data, the sender generates a random k-bit string, called the Initialization Vector, and then send it to the receiver in plaintext.
		- For the first block, the sender calculate the exclusive-or of the first block of the  plaintext $m(1) \oplus c(0)$, and run the result in the block-cipher algorithm to get the corresponding ciphertext block $c(1) = Ks(m(1) \oplus c(0))$, which is finally sent to the receiver.
		- For the sequential block later, the sender also generate the ciphertext block using the same algorithm $c(i)=Ks(m(i) \oplus c(i-1))$.
		=> Since the receiver know the key $Ks$, it can obtain $s(i)=m(i) \oplus c(i-1)$, and since the receiver also know $c(i-1)$ and can obtain the plaintext $m(i)=s(i) \oplus c(i-1)$.
- The pros of this methods
	- The receiver can decrypt the message conveniently
	- Solve the problem of similar ciphertext of identical blocks
	- Can prevent intruder from sniffing the message, since only the sender and the receiver know the $Ks$ secret key.
	- The sender has to send only 1 overhead block => Reduce the bandwidth usage for long message.
### 2. Public key cryptography
![[Pasted image 20250603210308.png]]
- The operation method of the public key cryptography is quite simple that the sender and the receiver share the same public key and the encryption algorithm, while each of the side holds their own secret key without having to share it to each other.
	- However, the encryption/decryption methods must ensure that it is nearly impossible for an intruder to either determine the secret private key or somehow decrypt or guess the message.
	- The second concern is that there must be a way to verify the sender, since any intruder can claim to be a legitimate entity.
- The most common public key algorithm is [[RSA]], which makes extensive use of modulo-n arithmetic, and there are 2 main components of this algorithm
	- The choice of the public key and private key
	- The encryption and decryption algorithm.
- The selection steps are as follow
![[Pasted image 20250603211723.png]]
- The after the selection of all the public and private key, the communication can be as follow
	- Suppose A wants to send B a bit pattern represented by an integer number $m (m < n)$. To encode, A performs the exponential $m^e$, and then computes the encrypted value $m^emod (n)$
	- To decrypt the ciphertext, B will compute $c^dmod(n)$
- However, [[RSA]] is at least 100 times slower than [[DES]] in software and between 1000-10000 times in hardware. Thus, in practice, RSA is normally used in combination with symmetric key cryptography by the following way.
	- A choose a symmetric key $Ks$ used for symmetric key cipher using [[DES]] or [[AES]], and encrypt that symmetric key $Ks$ using the B's public key in [[RSA]] that is computing $c=Ks^emod(n)$ and send the encrypted symmetric key to B.
	- B receive $c$ and uses its private key to decrypt the $Ks$ using the [[RSA]] algorithm and then use $Ks$ to encrypt the message by symmetric key cryptography.
	=> ==Public key cryptography is used only to encrypt the shared symmetric key, not for the whole message, and the security of the algorithm is ensured since there is no known algorithm that can quicky factoring a number which is multiplier of prime numbers==.
	