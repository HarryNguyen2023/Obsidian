## I. Overview
![[Pasted image 20250921163741.png]]
- **Trivial File Transfer Protocol** ([[TFTP]] ) is a lightweight, [[UDP]]-based protocol designed for simple file transfers between client and server, typically used in scenarios such as
	- Bootstrapping network devices (e.g. routers, embedded devices)
	- Transferring firmware.
- It was originally defined in [[RFC783]] and revised in [[RFC1350]], which remains the core specification.
- Unlike more complex protocols such as [[FTP]] and [[SFTP]], [[TFTP]] does not support more advanced features such as
	- Directory listing
	- User authentication
	- Encryption
=> **It is suitable for environments where simplicity and low overhead are prioritized, but it is also limited due to vulnerability to errors in unreliable networks and security risks like unauthorized access**.
## II. Operation
- [[TFTP]] follows the client-server model with a **lock-step** (stop and wait) transfer mechanism to ensure reliability over [[UDP]], which is inherently unreliable.
### 1. Connection establishment
- The client initiates the transfer by sending a **Read Request** (RRQ) or **Write Request** (WRQ) packet to the [[UDP]] port number 69.
- Each party then selects a random Transfer ID (TID), which becomes the source port for their packets and the destination port for the other.
	- The TID is mainly used to distinguish between simultaneous transfers.
- The server responds from its chosen TID port back to the client's TID port, effectively establish a connection without normal handshake like [[TCP]].
### 2. Data transfer
- File are then divided into fixed 512-byte blocks (except the last, which can be smaller)
- For **Read Request**: the server send the **DATA** packets starting with block #1, and the client acknowledges each with an **ACK** packet echoing the block number.
- For **Write Request**: the clients sends **DATA** packets after the server acknowledges with the **WRQ**, and the server then sends **ACK** for each **DATA** packet.
- This **lock-step** ensures no packet is sent until the previous one is acknowledged, preventing out-of-delivery.
	- If the packet is lost or corrupted and the sender receives no **ACK**, it will retransmit after a timeout, but this will lead to slow data rate.
- The data transfer ends when a **DATA** packets with less then 512 bytes is sent and acknowledged, or an error occur.
### 3. Error handling
- Error terminates the connection immediately.
	- An **ERROR** packet is sent (but not acknowledged or retransmitted), and the receiver termination via timeout if the **ERROR** is lost.
	- However, there is a special case when the packet arrives from an incorrect source port, an **ERROR** is sent without terminating the transfer, allowing recovery.
- Common issue includes
	- File not found
	- Access violation
	- Disk is full
	- Illegal operations
	- Unknown TID
	- File already exists
### 4. Modes of operation
- **Netascii**: Transfer data as 8-bit ASCII with modifications for line ending (e.g. CR/LF to local convention), similar to [[Telnet]], useful for text files requiring platform-specific translation.
- **Octet**: Binary mode, transfer raw 8-bit data without modification, ideal for images, firmware, or any non-text data.
- **Mail**: Obsolete, sends data to a user instead of a file, using **Netascii**.
### 5. Security
- Since [[TFTP]] has no built-in authentication or encryption, making it insecure for public networks, it should be restricted to trusted environments or user with [[Firewall]]/[[VPN]]s.
- Limitation also includes no support for large files without extensions, potential for duplicate transmission and reliance on [[UDP]]'s unreliability.
## III. Packet format
- **Read Request** (RRQ)
![[Pasted image 20250921200053.png]]
- **Write Request** (WRQ)
![[Pasted image 20250921200128.png]]
- **DATA**
![[Pasted image 20250921201006.png]]
- **ACK**
![[Pasted image 20250921200954.png]]
- **ERROR**
![[Pasted image 20250921200403.png]]
## IV. Configuration
- Install packages
```sh
sudo apt update
sudo apt install tftpd-hpa tftp-hpa
```
- Configuration server
	- Create the directory: `sudo mkdir -p /srv/tftp && sudo chown -R tftp:tftp /srv/tftp`
	- For write access: add `--create` to `TFTP_OPTIONS`
```sh
# Edit /etc/default/tftpd-hpa
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/srv/tftp"  # Or /var/lib/tftpboot
TFTP_ADDRESS="0.0.0.0:69"
TFTP_OPTIONS="--secure"  # Allows chroot to directory for security
```
- Start and enable daemon service
```sh
sudo systemctl restart tftpd-hpa
sudo systemctl enable tftpd-hpa
```
- [[Firewall]] configuration
```sh
sudo firewall-cmd --add-port=69/udp --permanent
```
- Command client to get a file name `viga.txt`
```sh
tftp localhost -c get viga.txt
```