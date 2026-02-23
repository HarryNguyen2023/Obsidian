## I. Overview
![[Pasted image 20250921114538.png]]
- **Network File System** [[NFS]], is a distributed file system protocol that enables clients to access files and directories on remote servers over a networks as if they were stored locally.
- It was originally developed by **Sun Microsystems** in 1984, and operates on a **client-server** model where the server exports file systems, and client mount them for access.
- It is designed for transparency, allowing applications on the client to perform file operations (e.g. read, write, create, delete) without knowing the files are remote.
- [[NFS]] is stateless, **meaning the server doesn't track client state between requests**, but introduces stateful features in later versions for improving reliability and performance.
- [[NFS]] is particularly prevalent in [[Unix]]-like systems such as [[Linux]], where it facilitates shared storage in environment such as data centers, clusters or enterprise network.
## II. NFS versions
- The [[NFS]] has evolved through several versions
	- **NFSv2** (RFC1094): 
		- The earliest version, ==stateless==.
		- 32-bit limitation (maximum file size of 2GB).
		- ==Synchronous operations==, which can lead to performance bottlenecks and relies on side-band protocols for feature like file locking.
	- **NFSv3** (RFC1813):
		- ==Stateless==
		- 64-bit file sizes and offsets
		- ==Asynchronous== writer for better performance, and support for large transfer files.
		- Add operations such as **READDIRPLUS** for efficient directory reads and improves error handling.
	- **NFSv4** (RFC3530/7530)
		- Fully ==stateful==
		- Integrate mounting, locking and other features into the core of the protocol.
		- Support compound operations (bundling multiple requests into 1 for efficiency)
		- Delegations (client-side caching with server callbacks)
		- Parallel NFS for scalable access.
- **The client will negotiate the highest supported version with the server during mounting if not explicitly specified**.
## III. Core operation
### 1. Network layers
- [[NFS]] is built on top of several lower protocols to handle communications, data encoding, and transport, from top-down
	- **Remote Procedure Call** ([[RPC]]): [[NFS]] uses **Open Network Computing** [[RPC]] as its foundation, which allows the client to 
		- Invoke procedures on the server remotely, such as file reads or writes.
		- Authentication mechanisms and handle request/response sequencing.
		- Service like `nfsd` and `rpc.mountd` will handle these calls.
	- **External Data Representation** (XDR): Part of the [[RPC]], it ==standardizes data encoding (e.g. big-endian integers) to ensure platform-independent communication between heterogeneous systems==.
	- **Transport protocols** ([[UDP]]/[[TCP]]/[[RDMA]]):
		- [[UDP]]: Used in **NFSv2** and optionally in **NFSv3** for stateless, lightweight operations, limited to small packet size (e.g. 8Kb), making it less suitable for large transfer or unreliable networks.
		- [[TCP]]: Default for **NFSv3** and mandatory for **NFSv4**, providing reliable, connection oriented transport with congestion control, enabling larger read/write sizes (up to 1 MB) and better performance on WAN.
		- [[RDMA]] (**Remote Direct Memory Access**): An optional high performance transport for [[NFS]] over [[RDMA]]-capable networks (e.g. InfiniBand), reducing CPU overhead by allowing direct memory transfer.
- The **NFSv4** simplifies transport by using a single port number **2049** for all operations, instead of dynamic port numbers in previous versions.
### 2. Connection establishment
- In order to establish the connection between client and servers, we need to perform those following steps
	- **Server preparation**: 
		- [[NFS]] server run daemons like `nfsd` (handles file operations) and `rpc.mountd` (handles mount requests)
		- Server registers with the `rpcbind` (portmapper) on port 111, which maps [[RPC]] program numbers to dynamic ports.
		- It then exports directories via `/etc/exports`, specifying paths, client IP, and options such as (e.g. `rw`, `sync`, ...)
	- **Client initiation**:
		- Clients use the `mount` [[CLI]] (e.g. `mount -t nfs server:/path /mountpoint`)
		- It first contracts the server's `rpcbind` on port 111 to query the port for `rpc.mountd`.
	- **Mount Handshake**:
		- The client sends a mount request to `rpc.mountd` on server via port 111, which will authenticates the client (based on IP address or credentials) and returns a file handle (an opaque identifier for the root of the exported file system).
		- For **NFSv4**, mounting is integrated into the protocol, eliminating a separate `mountd`.
	- **File Operations**:
		- Once mounted, the client sends [[RPC]] calls to the server's `nfsd` on port 2049 or a dynamic port.
		- Request includes like **LOOKUP** (find file), **READ/WRITE**, and **COMMIT** (ensure data persistence).
		- In stateful **NFSv4**, the server maintains session state, using callbacks to the client.
	- **Error handling and Retries**:
		- If connection fails, client can use option like `soft` (time out after retries) or `hard` (retry indefinitely).
## IV. Configuration
- The network configuration for [[NFS]] involves server exports, client mounts, port management and [[Firewall]] rules
	- **Server configuration**
		- Edit [[Network Filesystem]] such as `/etc/exports` to defines shares, which will exports the directory to the specified subnet with read-write access, synchronous writes, and no subtree validation
		```sh
		/nfs/share1 192.168.1.0/24(rw,sync,no_subtree_check)
		```
		- Reload export by [[CLI]] `exportfs -ra`
		- Start server daemon service: `systemctl start nfs-server`.
	- **Client configuration**:
		- Use `mount` [[CLI]] `mount -t nfs -o tcp,timeo=60 server:/nfs/share1 /mnt/nfs`
		- For persistent mount, add to `/etc/fstab`
		```sh
		server:/nfs/share1 /mnt/nfs nfs rw,tcp,hard,intr 0 0
		```
	- **Port and Firewall**:
		- Core port 111 (`rpcbind`, [[UDP]]/[[TCP]]), 2049 ([[NFS]], [[UDP]]/[[TCP]])
		- [[Firewall]] rules
		```sh
		firewall-cmd --add-port=2049/tcp --permanent
		firewall-cmd --add-port=111/tcp --permanent
		```
		- Notice that for **NFSv4**, only port 2049 is required for configuration, use `nolock` if locking ports are blocked.
	- **Security configuration**:
		- **NFSv4** mandates strong security via **RPCSEC_GSS** (e.g. Kerberos with `sec=krb5` for authentication, `krb5i` for integrity, and `krb5p` for privacy/encryption)
		- Earlier version uses the weaker **AUTH_SYS** ([[UID]]/[[GID]]) mapping, configure the `/etc/idmapd.conf` for **NFSv4** ID mapping.
## V. Addition
- **Caching and coherence**: client caches attributes and data (controlled by `ac/noac`, `actimeo=n`), **NFSv4** uses delegation for exclusive caching.
