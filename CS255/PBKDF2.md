## I. Overview
- [[PBKDF2]] is a ==Password-Based Key Derivation Function== version 2, in which a key or more secret keys is generated from the input password using a **Pseudorandom Function** ([[PRF]]).
- The generated key can be used as an encryption key or as a hash value that needs to be stored in the database.
- [[PBKDF2]] is considered as a modern hashing algorithm that is being used nowadays ==since it has a considerable computational cost which reduces the vulnerabilities of brute force attack==.
- However, since [[PBKDF2]] uses relatively small amount of RAM and can be efficiently implemented on [[GPU]] or [[ASIC]], it is not resistant to [[GPU]] attack and [[ASIC]] attack.
## II. Most common password security attack
### 1. Brute force attack
- [[Brute Force Attack]] or an exhaustive search is a common attack which compares all the hash value of possible combinations of a targeted password until the correct password is discovered.
- This is a very time consuming attack, since it needs to try on all the combinations of the targeted password.
- However, it is possible to break a weak password in only a few seconds, if the password is protected by old **hashing algorithms** such as [[MD5]].
- Hence, user is suggested to
	- Use longer and more complex passwords which include all the types of characters.
	- Remove usernames, pet names, birth dates, other related data from the password.
### 2. Rainbow table attack
- [[Rainbow Table]] is a pre-computed table which includes plaintext passwords and the respective hash value according to the hashing algorithm that is being used, **supposed the attacker has an in advanced knowledge of the type of hashing algorithm used in the database system**.
![[Pasted image 20250706203448.png]]
- Thus, user is expected to always use random passwords than most commonly used passwords, to decrease the probability of the password being cracked.
- Since the table is pre-computed, the time and cost consuming will used only for comparing the password hashes.
## III. Salting
- Salting is a technique that has been invented to protect the hashing function from the [[Rainbow Table]] attack.
- A [[Salt]] is a **fixed-length cryptographically strong random value that is added to the input of hash functions to create unique hashes for every input**, regardless of the input not being unique.
- Each [[Salt]] must be unique for every user and generally stored in the database along with the hashed password.
![[Pasted image 20250706203936.png]]
- Due to the uniqueness of the [[Salt]], an attacker has to crack hashes one at a time using respective [[Salt]]s, rather being able to calculate a hash once and compare it against every stored hash value.
- Nowadays, most of the hashing algorithms use [[Salt]] as a security measure.
## IV. Operation
### 1. Key derivation process
```python
DK = PBKDF2(Password, Salt, PRF, c, dkLen)
```
- The [[PBKDF2]] key derivation requires 5 inputs
	- Password
	- Salt
	- [[PRF]]: Pseudorandom Function
	- c: the number of iteration that need to be performed
	- dklen: generated key bit length.
```sh
Output length of PRF = Length of one sub-key in bits = hlen

Length of the derived key value (hashed value) = dkLen

Therefore, no.of sub-keys generated = dkLen/hlen
```
### 2. PRF
- A [[PRF]] looks like a random function, but since it is calculated from the computer, it can only be nearly random.
- [[HMAC]]-[[SHA-1]] is the default [[PRF]] used in [[PBKDF2]]. Even though [[SHA-1]] is prone to length extension attacks, [[HMAC]]-[[SHA-1]] seems still secure because of the modification.
- [[HMAC]] is a kind of hashing algorithms that has slight modifications compared to normal hashing function such as [[SHA-1]] or [[SHA-256]].
- [[HMAC]] has a great resistance towards crypto attacks since it is using the hashing concept twice
![[Pasted image 20250706210320.png]]
- ==Note that the security of the hash function mainly depend on the time it takes to hash a password, so increasing time will increase the security of the hashed password==.
	- But it is not a good practice to increase the derived key length (*dklen*) to increase the hashing time because it takes more memory without a particular requirement.
	- ==To increase the hashing time, it is a good practice to increase the iteration count *c*==.
	
