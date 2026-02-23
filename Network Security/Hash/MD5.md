## I. Overview
- [[MD5]] (Message Digest 5) is a [[Network Cryptography]] hash functions algorithm that takes the message as input of any length and changes it into a fixed-length message of 16 bytes (128-bit).
- Nowadays, ==it is still the most commonly used message digest for non-cryptographic functions==, such as used as a checksum to verify [[Message Integrity]], compressing large files into smaller ones securely, ...
![[Pasted image 20250612205445.png]]
- Some applications of [[MD5]]
	- Used as checksum or generating [[MAC]] for verifying [[Message Integrity]].
	- Used for data security and encryption.
	- Used for version control systems to manage different versions of files
	- Used to be used in digital signatures, but replaced by more secure hashing function such as [[SHA-256]].
- The pros and cons of [[MD5]]
	- Pros
		- Faster and simple to understand and implement.
		- Generate strong password in 128-bit format (Most of the web developers use [[MD5]] algorithm to secure the passwords of users).
		- Relatively low memory requirement to implement [[MD5]]
	- Cons
		- The is still the chance of hash collision
		- Provide poor security compared to [[SHA-1]] or [[SHA-256]]
		- Has been considered to be an insecure algorithm since 128-bit is no more hard to be decrypt by computer, nowadays.
		- Neither symmetric nor asymmetric algorithm.
## II. Operation
### 1. Padding
- Since the hashing algorithm requires the the message to be divided into blocks of 512-bit, we must append padding bits so that the total length after padding is 64-bit less than the exact multiple of $512 * n$.
### 2. Append length bit
- The reserved 64-bit in the previous step will be filled in this step by 64-bit represented the original length of the message by $Length mod(64)$.
- Then the total length will be the multiple of 512.
### 3. Dividing
- Next, we divide the above message into blocks of 512 bits.
![[Pasted image 20250612211518.png]]
### 4. Initializing the accumulator
- We use the 4 buffers A, B, C, D, each 32-bit, each has a predefined value
```
    - A = 0x67425301  
    - B = 0xEDFCBA45  
    - C = 0x98CBADFE  
    - D = 0x13DCE476
```
![[Pasted image 20250615151440.png]]
### 5. Processing the blocks
- Here the total of 64 operations will be performed in 4 rounds, each of which performs 16 operations, and in each round we will perform the different function.
- Each 512-bit block is also separated into 16 * 32-bit sub-blocks to perform the above operations.
![[Pasted image 20250612212258.png]]
- After applying the function, we perform an operation on each block
	- Output of B, C and D are taken and then the function F is applied to them, and add $mod(2^{32})$ of this output with A, to ensure the length of 32-bit. 
	- Add the M[i] (32-bit message) with the output of the $1st$ step.
	- Add 32-bit constant K[i] to the output of the second step
	- The do left ship operation by n $M << n$, and all again is $mod(2^{32})$.
	- In the next round, the result of A will be fed into B, and the same steps are used for all other rounds.
![[Pasted image 20250612212027.png]]
## III. Code
- The code below simply implement the [[MD5]] algorithm using the ==openssl== library using C
```c
// importing the required libraries
#include <stdio.h>
#include <string.h>
#include <openssl/md5.h>

int main() {
    // making a message
    unsigned char digest[MD5_DIGEST_LENGTH];
    char inputstring[] = "This is a message sent by a computer user.";

    // encoding the message using the library function
    MD5((unsigned char*)&inputstring, strlen(inputstring), digest);

    // printing the hash function
    printf("Hash of the input string:\n");
    for(int i = 0; i < MD5_DIGEST_LENGTH; i++) {
        printf("%02x", digest[i]);
    }
    printf("\n");
    return 0;
```