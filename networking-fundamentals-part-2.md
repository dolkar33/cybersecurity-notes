# Networking Fundamentals, Part 2: TCP/IP, Switches, DHCP and the Handshake

This is the second part of my networking notes. Part 1 covered DNS, IP addresses, ports, VPNs and firewalls. This one covers the TCP/IP model, the difference between a switch and a router, how a device gets an IP address, and how a TCP connection starts.

## The TCP/IP model

TCP/IP is the model the real internet is built on. It has 4 layers, while the OSI model has 7. OSI is mainly for teaching, and TCP/IP is what actually runs.

1. **Application:** what apps use to talk over the network. HTTP, HTTPS, DNS, DHCP, email and TLS all live here.
2. **Transport:** cuts data into pieces, adds the port number, and chooses TCP (reliable) or UDP (fast).
3. **Internet:** adds the IP address and chooses the route. Routers work here, and so does `ping`.
4. **Network Access:** moves data to the next device on the same local network using MAC addresses, and covers the physical wires and wifi signals. Switches work here.

Compared with OSI, TCP/IP merges the top three layers (Application, Presentation, Session) into one Application layer, and the bottom two (Data Link, Physical) into one Network Access layer. A side effect is that TLS has no confusing place to sit. It's just in the Application layer.

Short version: OSI is a 7-layer teaching model. TCP/IP is the 4-layer model the internet really uses.

## Switch vs router

A switch connects devices inside one network, using MAC addresses. A router connects different networks, using IP addresses.

- **Switch:** works at the Network Access layer. In an office, it's what lets computer A send a file to computer B.
- **Router:** works at the Internet layer. It's what connects the office to the internet and picks the path between networks.

At home, one box usually does both, plus wifi. That's why people mix the two up.

## IP address vs MAC address

A MAC address is built into a device's hardware. An IP address is given to the device by the network it joins. That's why my phone has a different IP address at home, at a cafe, and on mobile data, but always the same MAC address.

The IP address stays the same for the whole trip to the server. The MAC address changes at every hop, because it only means "the next device."

## DHCP and the DORA process

**DHCP** (Dynamic Host Configuration Protocol) is a protocol that automatically gives a device an IP address when it joins a network. Without it, every device would have to be set up by hand. At home, the router does this job.

A device that has just joined a network has no IP address yet, so it can't ask for one in the normal way. DHCP solves this with four steps, called **DORA**, after the first letter of each step:

1. **Discover:** the device sends a message to every device on the local network (this is called a **broadcast**), asking whether anyone can give it an address. It identifies itself using its **MAC address**, since that's the only address it has.
2. **Offer:** the DHCP server replies with an available IP address, along with other settings such as the router's address and the DNS server to use.
3. **Request:** the device accepts the offer.
4. **Acknowledge:** the server confirms, and the device can now use the network.

The address is only **lent** for a set time, called a **lease**. When the lease ends, the device renews it or gives the address back so another device can use it.

**Example:** my phone joins home wifi. It announces "I need an address," the router offers `192.168.1.5`, the phone accepts, and the router confirms. Now the phone can use the internet.

## The TCP handshake

Before TCP sends any real data, it checks that the other side is there and listening. It's like a phone call: "hello?" "yes, I hear you, can you hear me?" "yes."

The technical names are:

1. **SYN:** "I want to start a connection."
2. **SYN-ACK:** "OK, I'm ready, are you?"
3. **ACK:** "Yes, ready."

Only after these three steps does the real data start. The HTTPS lock (TLS) is set up after the TCP handshake.

## Why this matters for security

- **Port scanning:** a scanner sends a SYN to a port and watches the reply. A SYN-ACK means the port is open. A reset means it's closed. No reply often means a firewall is dropping it.
- **SYN flood:** an attacker sends lots of SYN messages and never finishes the handshake, so the server runs out of room. It's a type of DDoS attack.
- **Fake DHCP server:** a device usually trusts the first offer it gets. An attacker on the same wifi can pretend to be the DHCP server and hand out a fake router or DNS server, so my traffic goes through them. It's one reason public wifi is risky.

## Mistakes I made while learning

- I said a router works with MAC addresses at the last hop. That's a switch. The router reads IP addresses.
- I asked how a phone could be without an IP address. I thought it was something the phone owns. It's actually lent by the network, while the MAC address is the one built into the hardware.
- I thought the MAC address changes at each hop to stop hackers. It changes only because each hop has a different next device. It isn't a security feature, and MAC addresses can be faked. What protects my data is encryption.
