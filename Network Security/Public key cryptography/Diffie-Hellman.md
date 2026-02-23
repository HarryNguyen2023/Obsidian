## I. Overview
![[Pasted image 20250724221334.png]]
- [[Diffie-Hellman]] key exchange is a method of digital encryption that used to securely exchange cryptographic keys between 2 parties over the insecure public channel without directly transmitting the keys or the encryption of the keys over the internet.
- By this method, even though the 2 parties doesn't share together any information of the keys and have no prior knowledge of each other, but they still can generate the cryptographic keys together.
- Nowadays, [[Diffie-Hellman]] is used in many protocols such as [[TLS]], [[SSH]], [[IPsec]] for
	- [[Public key]] encryption
	- **Password-authenticated key agreement**: prevent [[man-in-the-middle]] attack.
	- **Forward secrecy**: protects against the compromising of keys by generating new key pairs for each session.
- Another method for [[Public key]] encryption mechanisms are the [[RSA]] or [[ElGamal]] algorithm.
## II. Operation
- Step 1: First, the 2 parties must mutually agree in private on 2 positive whole numbers $p$ and $q$ such that
	- $p$ (the modulus) is a very large prime number.
	- $q$ (the base), called the generator, which is a small integer less than $p$.
- Step 2: Each party then chooses a private key $a$ and $b$
- Step 3: Next, each party will compute their public keys and sends to each other
	- $A=q^amod(p)$
	- $B=q^bmod(p)$
- Step 4: Both parties, then continue to compute the shared secret key, by combining the received public key from the above step and their own private key, and ==surprisingly both $S$ equal to each other==.
	- $S=B^amod(p)$
	- $S=A^bmod(p)$
- The [[Diffie-Hellman]] algorithm relies on the discrete logarithm problem, which makes it computationally infeasible for an eavesdropper to deduce the private key $(a,b)$ from the public key $(A,B)$, or to compute the shared secret $S$ from the intercepted value $(p,q,A,B)$ as $S$ is a very large number.
## III. Vulnerability
- The most serious limitation of the [[Diffie-Hellman]] algorithm is the lack of [[End-point Authentication]], thus, it should be used in conjunction with a recognized authentication method, such as [[Digital Signature]] and [[CA]] to verify the identities of the users over the public communication medium.
- It is also vulnerable to [[logjam]] attack, especially against [[TLS]] protocol as it downgrade the [[TLS]] connection to 512-bit cryptography, enabling the attacker to read and modify data that is passed through the connection.
	- [[Diffie-Hellman]] can still be secure against [[logjam]] if implemented correctly, with a 2048-bit key.
- Nowadays, to enhance the efficiency of the [[Diffie-Hellman]] algorithm, most updated protocols has shifted to use the **Elliptic curve** [[Diffie-Hellman]] or [[ECDH]], which provides a more robust algorithm against many threat models including the [[Side-channel Attack]], as well as better computation time and memory requirement.