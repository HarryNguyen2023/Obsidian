## I. Overview
- [[ElGamal]] encryption is another [[Public key]] cryptosystem, that used to encrypted communication between 2 parties over public communication channel, and is named after its inventor **Taher ElGamal** (1985).
- Similar to [[Diffie-Hellman]] algorithm, ==this cryptosystem is based on the difficulty of finding discrete logarithms in a cyclic group== that is even if we know $g^a$ and $g^b$, it is extremely difficult to compute $g^{ab}$ .
- Nowadays, this algorithm is widely used for
	- Secure data transmission (e.g. [[Signal]] protocol)
	- [[Digital Signature]]
## II. Operation
![[Pasted image 20250724224552.png]]
### 1. Key generation
- ==Public parameters==: select a large prime number $p$ and a generator $q$ of the multiplicative group.
- ==Private key==: select a private key $x$ such that $1 \leq x \leq p-2$
- ==Public key==: Compute $h=q^xmod(p)$ and the public key will be $(p,q,h)$ while the private key is $x$.
### 2. Encryption
- To encrypt the message $M$
	- Choose a random integer $k$ such that $1 \leq k \leq p-2$
	- Compute $C1=q^kmod(p)$
	- Compute $C2=M.h^kmod(p)$
	- The ciphertext is now $(C1,C2)$
### 3. Decryption
- To decrypt the ciphertext $(C1,C2)$ using the private key $x$
	- Compute the shared secret key: $S=C1^xmod(p)$
	- Compute $S^{-1}mod(p)$
	- Compute the original message $M=C2.S^{-1}mod(p)$
### 4. Idea
- The idea behind the [[ElGamal]] is that the message $M$ is masked by multiplying $q^{ak}$ to it, and to remove that mask, a clue with the form $q^k$ is provided.
- Unless someone knows $a$, he will not be able to retrieve $M$ since finding the discrete log in a cyclic group is difficult and simplifying knowing $q^a$ and $q^k$ is not good enough to compute $q^{ak}$
## III. Drawback
- The above conventional [[ElGamal]] encryption is very costly to be implemented in practice, since it requires us to generate a very large `g` number that can be up to thousands of bits, and the cost for computing the modular exponentiation of a large number like that is super expensive.
- Thus, nowadays, we have moves on to use **Elliptic Curve Cryptography** ([[ECC]]), which is based on the **Elliptic Curve Discrete Logarithm Problem** ([[ECDLP]]) - given a point `P` and `Q = k * P` on the curve, it's computationally hard to find the scalar `k`.