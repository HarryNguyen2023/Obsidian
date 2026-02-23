## I. Overview
- This algorithm is used by 2 parties to exchange encrypted messages based on a shared secret key, which will be exchanged by some key agreement protocol such as the [[X3DH]] to agree on the shared secret key.
- To ensure the compromise of the the future message does not affect the compromise of the past messages, the parties will have derive new keys for every [[Double Ratchet]] message so that earlier keys cannot be calculated from later ones.
- The parties also send [[Diffie-Hellman]] public values attached to their message, and the result of the [[Diffie-Hellman]] calculations are mixed into the derived keys so that later keys cannot be calculated from earlier ones.
## II. Operation
### 1. KDF chains
- The Key Derivation Function (KDF) is a cryptographic function that takes a secret and ==random KDF key== and some input data to return output data.
- The output data must be indistinguishable from random provided the key isn't know, and if the key is not secret and random, the KDF should still provide a secure hash algorithm, meeting the KDF definition.
- The term [[KDF Chain]] is use when many KDF functions are sequentially interconnected so that the output data of 1 function will be used as an input of another function.
![[Pasted image 20250720201609.png]]
- The [[KDF Chain]] has some following properties
	- ==Resilience==: the output keys appear random to an adversary without knowledge of the KDF keys.
	- ==Forward secrecy==: output keys from the past appear random to an adversary who learns the KDF key at some point in time.
	- [[Break-in Recovery]]: future output keys appear to be random to an adversary who learns the KDF key at some point in time, provided that future inputs have added sufficient entropy.
- Each [[Double Ratchet]] session will store a KDF key for 3 chains:
	- Root chain
	- Sending chain
	- Receiving chain (==the sender's receiving chain matches the receiver's sending chain and vice versa==)
- When messages are exchanged, both clients also exchange new [[Diffie-Hellman]] public keys
	- The [[Diffie-Hellman]] output secrets become the inputs of the root chain.
	- The output keys from the root chain become the new KDF keys of the sending and receiving chain.
	- The output keys of the sending chain and receiving chain will become the [[AES]] key for encrypting and decrypting the exchanged messages.
### 2. Symmetric-key ratchet
- Every message sent and received is encrypted with a unique ==message key==, which is the output keys from the sending and receiving [[KDF Chain]]s, while the KDF keys for these chains are called chain keys.
- Since implementation of the [[KDF Chain]], the ==message key== will be changed for every message which will satisfy the ==Forward Secrecy== properties of the [[Double Ratchet]] algorithm.
- Notice that the input data for the sending and receiving chain are constant, so these chains don't provide [[Break-in Recovery]].
	- The sending and receiving chains just ensure that each message is encrypted with a unique key that can be deleted after encryption or decryption.
	- Calculating the next chain key and message key from a given chain key is a single ==ratchet step== in the ==symmetric-key ratchet==.
	- Since the messages keys are not used to derive any other keys, ==message keys== may be ==stored without affecting the security of the other message keys==, to handle out-of -order messages.
	![[Pasted image 20250720203758.png]]
### 3. Diffie-Hellman ratchet
- If an attacker can steal one party's sending and receiving chain keys, he or she can compute all future message keys and decrypt all future messages. Thus, to prevent this the [[Double Ratchet]] algorithm combine the above symmetric-key ratchet with the DH ratchet which will updates chain keys based on the [[Diffie-Hellman]] outputs.
- To implement the DH ratchet, each party need to generates a [[Diffie-Hellman]] key pair (a public and a private key) which becomes their current ratchet key pair.
- Every message from either party begins with a header containing the sender's current ratchet public key, and when a new ratchet public key is received from the remote party, a ==DH ratchet step is performed which replaces the local party's current ratchet key pair with a new key pair==.
- This will result in a **"ping-pong"** behavior as the parties take turns replacing ratchet key pairs, so that an eavesdropper who briefly compromises one of the parties might learn the value of a current ratchet private key, but that key will next be replaced by an uncompromised one.
![[Pasted image 20250720205517.png]]
- So a full DH ratchet step consists of updating the root [[KDF Chain]] twice, and using the KDF output key as new receiving and sending chain keys.
![[Pasted image 20250720205851.png]]
### 4. Double ratchet
- Combining the symmetric-key ratchet and the DH ratchet gives the [[Double Ratchet]]
	- When a message is sent or received, a symmetric-key ratchet is applied to the sending or receiving chain to derive the message key.
	- When a new ratchet public key is received, a DH ratchet step is performed prior to the symmetric-key ratchet to replace the chain keys.
	![[Pasted image 20250720210417.png]]
### 5. Out-of-order messages
- The [[Double Ratchet]] handles lost or out-of-order messages by including in each message header 2 value, so that the receiver can advance to the relevant message key while storing skipped message keys in case the skipped messages arrives later
	- The message's number in the sending chain (N=0,1,...)
	- The length (number of message keys) in the previous sending chain (PN).
- On receiving a message, if a DH ratchet is triggered then the received $PN$ minus the length of the current receiving chain is the number of skipped messages in that receiving chain.
- If a DH ratchet step isn't triggered, then the received $N$ minus the length of the receiving chain is the number of skipped message in that chain.
![[Pasted image 20250720223418.png]]
### 6. Header encryption
- The header encryption is not mandatory in [[Double Ratchet]] algorithm, but it proved to be useful to prevent the attackers from learning the order of the messages, since the header of the messages will contain the ratchet public key, $PN$ and $N$ values.
- Tor perform this feature, each party need to store a symmetric header key and next header key for both the sending and receiving directions
	- ==The sending header key is used to encrypt the headers for the current sending chain==.
	- ==The receiving next header key is used to decrypt the received message==, and successful decryption will indicate that the recipient must perform the DH ratchet step.
- During the DH ratchet step, the next header keys will replace the current header keys and the new next header keys are taken as additional output from the root [[KDF Chain]].
![[Pasted image 20250720224950.png]]
## III. Security consideration
### 1. Secure deletion
- The [[Double Ratchet]] algorithm is designed to provide security against an attacker who records encrypted messages and then compromises the sender or receiver at a later time.
- But this can be defeated if deleted plaintext or keys could be recovered by an attacker with low-level access to the compromised device.
### 2. Recovery from compromise
- A compromise of secret keys or of device integrity can have a devastating effect on the security of future communications
	- The attacker could use the compromised keys to impersonate the compromised party using the compromised party's identity private key with [[X3DH]] to create a new session.
	- The attacker could substitute her own ratchet key via continuous active ==main-in-middle== attack, so maintain eavesdropping on the compromised session.
	- The attacker could modify a compromised party's RNG so that future ratchet private keys are predictable.
- Thus, if a party suspects its keys or devices have been compromised, it must replace them immediately.
### 3. Deletion of skipped message keys
- Storing skipped message keys introduce some risks
	- Attacker could induce recipients to store large numbers of skipped messages keys, possibly causing [[DoS]] attack due to consuming storage space.
	- The lost message may have been seen and recorded by an attacker, even though they didn't reach the recipient. Later, when the attacker can compromise the intended recipient to retrieve the skipped message keys.
- Thus, we need to set reasonable limits on the number of skipped message keys that will be stored (e.g. 1000)
- Deletion of the skipped message keys must also be conducted after an appropriate interval determined by timer or by number of events (e.g. messaged received, DH ratchet steps, ...)
### 4. Deferring new ratchet key generation
- During each DH ratchet step, a new ratchet key pair and sending chain are generated, but since the sending chain is not needed right away, these steps could be deferred until the party is about to send a new message => Increase security by shortening the lifetime of ratchet keys.
### 5. Truncating authentication tags
- If the ==ratchetEncrypt== function is implemented using CBC and [[HMAC]], then truncating the final [[HMAC]] output to 128 bits to reduce message size is acceptable.
