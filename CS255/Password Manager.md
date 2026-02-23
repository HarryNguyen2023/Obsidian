## I. Overview
![[Pasted image 20250720181643.png]]
- Since the biggest security weakness in modern software system lies in the users' passwords, this assignment of the [[CS255]] course of [[Standford]] university aim to provide a secure and efficient [[Password Manager]] system.
- ==Notice that on the side of the user of your password manager system, they have to choose strong passwords, which is long and unwieldy, for many different services that use password authentication, and therefor the user must recall many different passwords==.
- Thus, the [[Password Manager]] has showed up as a convenient way for users to use a unique, strong password for each service that requires password authentication.
## II. Implementation
### 1. System description
- In general, a [[Password Manager]] (also called a ==keychain==) application will store its password database on disk, protected by strong keychain password.
- While it is in use, it may store ==an 'unlocked' representation of the database in memory== from which ==it can provide the password for each desired domain==.
- This assignment requires us only to provide features to serialize and deserialize our data structures to string representations, so that it would be easy to complete a full [[Password Manager]] application by writing these representation to disk.
- Our [[Password Manager]] will keep its in-memory password data in a key-value store ([[KVS]]) represented by a [[Python]] dictionary whose keys correspond to domain names, and whose values correspond to passwords for that domain. For example, a sample [[Password Manager]] instance might store the following information
![[Pasted image 20250706124643.png]]
### 3. Storage encryption
- Naturally, ==writing the database to disk in the clear is not secure==, thus we will need to preserve both the ==Confidentiality== and ==Integrity== of the values in our [[KVS]].
	- Thus, we need to encrypt all the values (e.g. the passwords for different domains) using an authenticated encryption scheme, namely [[AES]]-CGM.
	- In order to accommodate a potentially large number of entries in the [[Password Manager]], we will need to encrypt and store each record individually in-memory, or ==it is not appropriate to encrypt the entire [[KVS]] as a single blob==.
	- We will use [[HMAC]] as our pseudorandom function ([[PRF]]).
- We don't want to leak any information about the domains the user has stored in the [[Password Manager]], but we also want to maintain the ability to search for the data corresponding to a specific domain.
	- Thus, ==the [[KVS]] should have its keys as the [[HMAC]] of each domain name==.
	- So that, to look up the data corresponding to domain name *x*, we need first compute the $HMAC(k,x)$, where *k* is the secret key for [[HMAC]], and check whether the result exists as a key in the [[KVS]].
- We also need to prevent the adversary from learning any information about the password lengths (by assuming the maximum length of any password to be 64 characters).
	- We should use the password-based key derivation function, [[PBKDF2]] to derive keys from a keychain password provided by the user.
	- [[PBKDF2]] is designed to be slow, and we will want to call it just once to derive a keychain key *k*.
	- ==Once we already have the output *k* of the [[PBKDF2]], we may use it as a key for [[HMAC]] to derive 2 sub-keys: one for [[MAC]] the domain names, and one for encrypting passwords using the [[AES]]-CGM==.
- Note that a secure [[Password Manager]] is not allowed to include the keychain password ( or even a hash of it or any other values that would leak information about it), or any of the secret key used, in the serialized password database on disk.
- Additionally, we should assume that an adversary has access to our source code, so that we cannot embed any values we hope to hide from the adversary in our code.
- Another layer of defense is the usage of [[SHA-256]] checksum of the entire content if the database when it is serialized for disk storage, to defend against certain attacks such as [[Rollback Attack]] or [[Replay Attack]].