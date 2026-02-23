## I. Overview
![[Pasted image 20250616224846.png]]
- As it name implies, [[Firewall]] is the gate between the an organization's LAN and the vulnerable public Internet, that used to prevent the undesired access resources inside our LAN system.
- A [[Firewall]] is a combination of hardware and software that isolates an organization 's internal network from the Internet at large, allowing some packets to pass and blocking others.
- There are 3 main goals of the [[Firewall]]
	- All traffic from outside to inside, and vice versa, must passes through the firewall
	- Only authorized traffic, as defined by the ==local security policy==, will be allow to pass.
	- The firewall itself is immune to penetration.
- Currently, [[Firewall]] is commonly implemented in routers and controlled remotely using the [[SDN]]. Besides, we can also easily create a [[Firewall]], from a Linux box using ==iptables== (public domain software that is normally shipped with [[Linux]])
## II. Firewall classification
### 1. Stateless (traditional)
- A stateless packet filter examines each datagram in isolation, determining whether the datagram should be dropped based on administrator specific rules.
- Filtering decisions are normally based on
	- IP source or destination address
	- IP protocol: [[TCP]], [[UDP]], [[ICMP]], [[OSPF]], ...
	- TCP or UDP source and destination port.
	- TCP flags bit: SYN, ACK, FIN, ...
	- ICMP message type
	![[Pasted image 20250616225953.png]]
- The administrator will configure the [[Firewall]] based on the security policy of the organization, which may take into account user productivity and bandwidth usage.
- In router, the [[Firewall]] can be implemented using [[Access List]] by applying feature such as [[Field Processor]], which can be configured in general or per interface, for example
![[Pasted image 20250616230301.png]]
### 2. Stateful
- Instead of making filtering decision on each packet in isolation, the stateful filters actually track [[TCP]] connection, and use this knowledge to filter packets.
- For example, in the above [[Access List]], the [[TCP]] packet with destination port 80 can be used by attacker to create a [[DoS]] attack, or map the internal network. Thus, we may want to block all the [[TCP]] [[ACK]] packet as well, but such approach will also the organization's internal users from surfing webs.
- This can be solved by using stateful [[Firewall]], since it keep the record information about each [[TCP]] connection, it can know which packet is expected to be received and put aside packets that are malformed by intruder.
### 3. Application gateway
![[Pasted image 20250617211956.png]]
- During the development of application layer, there is the the prerequisite for the [[Firewall]] to be capable of inspecting the content of the application layer data to make packet filtering decision. ==For example, an organization may want to grant the right for create the [[Telnet]] connection to outside servers to only a group of privileged users==.
- Such feature require the combination of traditional [[Firewall]] with application gateway, which all application data (inbound and outbound) must pass through.
	- Multiple gateways can run on the same host, but each gateway is a separate server with its own processes.
- The above example can be solved by applying the following scheme
	- The router's filter is configured to block all [[Telnet]] connection except those that originate from the IP address of the application gateway.
	- To establish the [[Telnet]] connection outside, the user must first set up the [[Telnet]] connection with the application gateway, which will prompts the user for user ID  and password.
	- The application gateway use these information to validate the right of the user, before setting up the [[Telnet]] connection to the outside server that the user may want to connect.
- Internal networks often have multiple application gateways, for example, gateways for [[Telnet]], [[HTTP]], [[FTP]] and e-mail. In fact, an organization's email server and Web cache are application gateways.
## III. Intrusion Detection System
- Indeed, even stateful [[Firewall]] can only defend our system from only some common type of attack from the intruder.
- In order to prevent complicated attack, we need a tool to deeply inspect the content of the packet to sign the signal of the attack, that tool is the Intrusion Detection System ([[IDS]]).
- When detecting suspicious packet, [[IDS]] can drop the packet or not and send the alert to the network administrating system.
- Nowadays, the [[IDS]] can detect a wide range of attacks, including network mapping (emanating, from ==nmap==), port scans, [[TCP]] stack scans, [[DoS]], worms and viruses, OS vulnerability attack, ...
![[Pasted image 20250617214205.png]]
- An organization can deploy 1 or more [[IDS]] sensors in its organizational network, and when more than 1 sensor is employed, they work in concert, sending information about suspicious traffic activity to a central [[IDS]] processor, which will collect and integrate the information and send alarm to the network administrator.
- The reason for using multiple [[IDS]] is that the operation of the [[IDS]] is very processing expensive, since it not only inspect the packet, but also compare each passing packet with ten of thousands =="signature"== (or signs of packets that are considered to be suspicious and is collected through the history of network attacks).
- The [[IDS]] can be classified into 2 categories
	- ==Signature-based==: based on comparing the packet to an extensive database of signatures, each of which is a set of rules pertaining to an intrusion activity, or simply a list of characteristics about a single packet, or may relate to the series of packets. However, its database is blind to attacks that has not been yet recorded.
	- ==Anomaly-based==: based of analyzing packet stream that are statistically unusual, for example, an inordinate percentage of [[ICMP]] packets or a sudden exponential growth in port scans and ping sweeps. And different from signature-based, they don't rely on records of existing attacks. But it is also extremely difficult to distinguish them from normal traffic.
- A famous open-source [[IDS]], with thousands of existing deployment, which can run on [[Linux]], [[Unix]] and [[Windows]] platforms, is ==Snort==.
	- Use the generic sniffing interface libcap, which is also used by [[WireShark]] and many other packet sniffers.
	- Can easily handle 100 Mbps of traffic.
	- Has a vast community of users and security expert that maintain its signature database, which may be updated only after a new attack only a few hours.