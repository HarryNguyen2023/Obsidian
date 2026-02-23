## I. Overview
- [[DNS]] stands for **Domain Name System** is the service that uses to resolve the name of  a web server into the IP address of that server, since the verbal name of the website would be easier for human to memorize than the IP address prefix.
- A [[DNS]] consists of 2 elements: server and client, which communicate together via [[UDP]] port `53`.
- [[DNS]] is normally used along with other protocol such as [[HTTP]] or [[SMTP]] to resolve the IP address of the hostname.
- [[DNS]] also provides the load distribution for web server, as famous websites are normally replicated over multiple servers, with each server running on a different end system and each having a different IP addresses, the [[DNS]] server would maintains the list of these IP address and each time sending the list to the host, it would rotate the first element in the list so that the load can be distributed evenly between those server.
## II. Structure design
![[Pasted image 20251214102159.png]]
- Normally, the [[DNS]] is structured in an hierarchical way, instead of a centralized [[DNS]] server to avoid **single point of failure** and distribute the traffic volume.
- The hierarchy of the [[DNS]] may comprises of 3 main level
	- Root server: provide the IP address of the **TLD** [[DNS]] server
	- TLD (**Top-level domain**) server: each associates with an generic domains (`.com, .edu, .org`) or a country domain (`.us, .vn`), and provides the IP address of the authoritative [[DNS]] server.
	- **Authoritative**: every organization with publicly accessible hosts on the Internet must provide publicly accessible [[DNS]] records that map the names of those hosts to the IP addresses, and the organization's authoritative [[DNS]] server to hold these records, or alternatively, the organization can pay to have these records store in an authoritative [[DNS]] server of some [[ISP]], but most large universities and companies maintains their own primary and backup authoritative [[DNS]] server.
- Indeed, there is actually one more type of [[DNS]] server called the local [[DNS]] server, which is maintained by local or residential [[ISP]], when a host connected to the [[ISP]], it would be provided the host with a list of its local [[DNS]] server (typically through [[DHCP]])
## III. Operation
- When the browser for example want to connect to a website `http:://www.harrynguyen2002.axon.vn`,
	- The host first send the [[DNS]] query message to its local DNS server via [[UDP]] protocol.
	- If the record is found, the local [[DNS]] server would replies to the host the desired IP address of the web server.
	- Else, the local [[DNS]] server will forward the message to the root [[DNS]] server, and base on the `.vn` suffix, it would return the IP address of the TLD [[DNS]] server `.vn`.
		- The local [[DNS]] server than resend the query to the TLD [[DNS]] server using the replied IP address. Here, the TLD server will notice the suffix `.axon.vn` and return the IP address of the authoritative [[DNS]] server of AXON company.
		- The local [[DNS]] server, next, resend the query to the authoritative [[DNS]] server of AXON, which will return the final result to the local DNS server.
		- The local [[DNS]] server than stores the record of the IP address and its associated hostname, before sending back the IP result to the browser on the host computer.