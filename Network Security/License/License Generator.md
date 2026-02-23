## I. Overview
![[Pasted image 20250804214309.png]]
- Nowadays, there are requirements for [[License]] of software system to prevent unauthorized copies, usage in virtualized environment, or limit the usage in time to a specific set of machines.
- Especially, on smart devices, such as [[IoT]] camera, or routers, [[License]] should be embedded to the device to prevent fake product devices from being capable of using our software system.
- Thus, open-source [[License Generator]] such as the [[Licensecc]] can be used in corporate with hardware system ID such as the [[MAC]] address of the network interface, CPU info or disk serial number, ... to generate the license for the hardware devices using the principle of [[Digital Signature]].
## II. Operation
- The license of the hardware device must include following properties
	- ==Unique for each end-device==.
	- ==Can be deployed to end-user without any security risk==.
	- ==Can verify both the authentication and integrity of the license at end-device==.
- Thus [[Digital Signature]] proves to be an efficient and reliable encryption mechanism to provide the [[License]] for those devices using [[MAC]] address (ideally unique for each device).
### 1. Generating the hardware ID
- The hardware ID is derived from a unique device attribute such as the [[MAC]] address, CPU ID or disk serial number, ...
- Then the ID is often hashed, using algorithm such as [[SHA-256]] or [[HMAC]] ==to create a fixed-length identifier, as well as a way to verify the integrity of the license==.
```c
unsigned char* mac = "00:1A:2B:3C:4D:5E";
unsigned char hash[SHA256_DIGEST_LENGTH];
SHA256(mac, strlen(mac), hash);
```
### 2. Create license data
- The fundamental data of the [[License]] may include
	- Hardware ID
	- Expiration date
	- Features
- This data will be serialized into a string or binary format.
### 3. Sign the license data
- A private key (from an [[RSA]] key pair or another asymmetric algorithm such as [[ElGamal]] or [[ECDSA]]) is used to generate the [[Digital Signature]] for the [[License]] data above.
- The signing process typically involves
	- Hashing the whole license data to a fixed-length digest.
	- Encrypting the digest with the private key to produce the [[Digital Signature]].
- The signature is then appended to the license file or data structure.
### 4. Verify the license
- On the end-device, the [[License]] is verified by checking the [[Digital Signature]] using the corresponding public key (stored inside the end-device)
- The verification process consists of
	- Recompute the hash of the license data
	- Decrypt the signature using the public key
	- Compare the decrypted hash value of the [[License]] data with the recomputed hash. If they match, the [[License]] is authentic and hasn't been tampered with.
	- Check if the hardware ID in the [[License]] matches the device's current hardware ID.
- If both the authentication and the integrity is checked, the [[License]] is considered to be valid on that end-device and the user can use the software provided on that device.
## III. Storage
- The [[License Generator]] principle above will only work correctly in case the private key, public key and the [[License]] is not tampered by any intruder, or accidentally adjusted by the users. Thus, the storage of those data is very important for the correct operation of the [[License]] on hardware device.
### 1. Private key
- Private key is used by the manufacturer to sign the [[License]] before it is stored into the end-devices and must be kept secure and confidential to prevent unauthorized license creation.
- Thus, ==the private key must not be stored on the end-device==, but the following storage
	- ==[[License]] server==
		- Physical secure or cloud-based with strong access controls (e.g. [[AWS]]/[[GCP]] with [[IAM]] policies)
		- Protected with authentication (e.g. [[SSH]] key-based access) and data encryption
	- ==Hardware Security Module (HSM)== (e.g. AWS CloudHSM or a physical device like YubiHSM), which provide tamper-proof storage and perform signing operations without exposing the key.
	- ==Encrypted storage==.
### 2. Public key
- The public key is stored on the end-device to verify the [[License]], so ==it must be accessible by our application but not must be kept secret==, as it cannot be used to forged license.
- However, we should ==limit the accessibility to the public key==, since
	- ==Prevent intruder from changing the public key==, which will disable all the software system on valid device.
	- ==Prevent accidentally adjustment of the public key== by the end-device users.
- Thus, public key is recommended to be stored into
	- ==Hard code to the application binary== (most recommended)
	- Separate file on the device
		- Must set permission to prevent unauthorized modifications
		- Use file integrity check (e.g. checksum, hash) to check if the file has been tampered.
	- Read-only storage.