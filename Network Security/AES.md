## I. Overview
- **Advanced Encryption Standard** (AES) is an [[Symmetric key]] algorithm that has been invented to replace the older [[DES]] algorithm as the key cryptography in many fields such as hard-drives, phones, computers and Internet communication system.
- Similar to any symmetric key algorithm, it requires a shared secret key between sender and receiver in order to encrypt and decrypt the content of the message. However, this algorithm must satisfy 2 conditions
	- ==Confusion==: complicating the relationship between the key and the ciphertext, the result of the ciphertext must rely on many bits of the key.
	- ==Diffusion==: spreading out the statistical structure of the plaintext, information in the plaintext must be spread out evenly across the ciphertext, or changing 1 bit of the plaintext must lead to the change in at least half of the bits of the ciphertext.
- Refer to [[Network Cryptography]], [[AES]] is block cipher that encrypt the message by dividing the message into blocks of similar size (128-bit = 16-byte block)
![[Pasted image 20250604213851.png]]
## II. Operation
### 1. Confusion
- The most common method to combine the secret key with the message in block cipher is using exclusive-OR operator. ==However, only apply the exclusive-OR between the plaintext and the key doesn't ensure the confusion properties of the encryption algorithm==.
- Thus, to apply the expansion of the key on the plaintext, [[AES]] used a collection of various version of an original key, in which each version has a slight difference that is previously defined by the algorithm such as adding some constant value, shifting the bytes, or swapping it, ... to be apply to the plaintext in sequential rows, in which the result of the previous row is the input of the next row.
	=> The bits of the expansion keys depend on each of the bit of the original key
![[Pasted image 20250604220417.png]]
- But if we only apply the expansion key in row, it's not different then applying 1 ley which is the multiplication of the expansion keys. Therefore, [[AES]] add another steps in each row is ==substitution==, in which each bytes is substituted by another pre-defined bytes by the algorithm, which is not following any common pattern
![[Pasted image 20250604220959.png]]
### 2. Diffusion
- In order to ensure the diffusion of the algorithm, [[AES]] apply 2 more operations in each of the encryption row
	- ==Mixing the columns==: Combining the columns togethers so that each column must depend on others columns
	![[Pasted image 20250604221533.png]]
	- ==Shifting the row==: Shifting the bytes in each row in a pre-defined pattern to mixing the properties of bytes in an nonlinear way
	![[Pasted image 20250604221900.png]]
- Here is the summary of all the cryptographic algorithms used in [[AES]].
![[Pasted image 20250604222108.png]]
- Actually, the [[AES]] can be applied using 3 different types of key, in which the longer the key, the harder the algorithm can be broken
![[Pasted image 20250604222300.png]]
