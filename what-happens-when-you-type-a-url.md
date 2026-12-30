# What Happens When You Type a URL (Networking Fundamentals)

## The big picture

When I type `youtube.com` and press Enter, my device sends two messages, one after the other. First it asks DNS for YouTube's IP address. Then it asks YouTube's server for the page.

## Step 1: DNS finds the IP address

My computer knows the name, but it needs the number (the IP address). Nobody has one giant list, so it asks around, getting closer each time:

1. My computer checks its own memory (the cache) first.
2. If it's not there, it asks a DNS resolver, usually run by my ISP.
3. If the resolver doesn't know, it asks a root server, which points to the `.com` servers.
4. The `.com` servers point to YouTube's own DNS server.
5. YouTube's DNS server gives the real IP address.

The resolver saves the answer for a while so the next visit is faster. Nobody knows everything. Each one only knows who to ask next.

## Step 2: The OSI Model

The **OSI model** (Open Systems Interconnection model) is a reference model that describes how data travels from one device to another over a network. It divides the process into **7 layers**. Each layer has one specific job and communicates only with the layers directly above and below it.

The OSI model is a teaching tool. The real internet uses a simpler model called TCP/IP, but the OSI layers are widely used to explain and troubleshoot networks.

### Layer 7: Application Layer

The layer closest to the user. It provides the network services that applications use to communicate.

**Examples:** HTTP, HTTPS, DNS, SMTP (email), FTP (file transfer)

When you type `youtube.com`, your browser makes its request at this layer.

### Layer 6: Presentation Layer

Prepares data so that both sides can understand it. It handles data formatting, compression, and **encryption**.

**Examples:** SSL/TLS encryption (the HTTPS lock), JPEG, PNG, MP4

*Note: in real networks, TLS does not fit neatly into one layer. The standard textbook answer is that encryption belongs to the Presentation layer.*

### Layer 5: Session Layer

Opens, manages, and closes the connection (session) between two devices. It keeps the conversation going while data is exchanged.

**Examples:** staying logged in to a website or app, resuming an interrupted download, login tokens

### Layer 4: Transport Layer

Splits data into smaller pieces and delivers it to the correct application using **port numbers**. It also decides how reliably the data is sent.

- **TCP** (Transmission Control Protocol) is reliable. It checks that every piece arrived, resends lost pieces, and keeps them in order.
- **UDP** (User Datagram Protocol) is faster but does not check delivery.

**Examples:** port 443 for HTTPS, port 80 for HTTP, port 53 for DNS

**Data unit:** segment (TCP) or datagram (UDP)

### Layer 3: Network Layer

Adds the **IP address** of the sender and receiver, and decides the path the data takes across different networks. This is called **routing**.

**Examples:** IP (Internet Protocol), routers, the `ping` command

**Data unit:** packet

### Layer 2: Data Link Layer

Transfers data between two devices that are directly connected on the same local network, using **MAC addresses**. It works one hop at a time.

**Examples:** Ethernet, Wi-Fi, switches

**Data unit:** frame

### Layer 1: Physical Layer

The physical transmission of raw bits (0s and 1s) as electrical signals, light, or radio waves.

**Examples:** Ethernet cables, fiber optic cables, Wi-Fi radio signals

**Data unit:** bits

## Packing and unboxing

When a device **sends** something, it packs the data from layer 7 down to layer 1, and each layer adds its own label, like putting a letter in bigger and bigger envelopes. When a device **receives**, it unboxes from layer 1 up to layer 7.

The rule: whoever sends a message packs it, and whoever receives it unboxes it. A request and its reply are two separate messages, so each has its own packer and unboxer.

Routers in the middle only unbox as far as layer 3. They read the IP address, choose the next step, and pass it on.

## IP address vs MAC address

- The **IP address** is the final destination. It stays the same for the whole trip.
- The **MAC address** is only the next device. It changes at every hop: phone to router, router to my ISP, and so on.

MAC addresses live only at layer 2.

## TCP and UDP

At layer 4 the data is cut into pieces and a port is added. There are two ways to send them:

- **TCP** checks that every piece arrived and resends lost ones. It's used for websites, email, and messages.
- **UDP** doesn't check, but it's faster. It's used for video calls and games.

## Example: sending a Discord message

1. My phone packs the message (7 to 1) and sends it.
2. Discord's server unboxes it (1 to 7) and reads it.
3. The server packs an "ok, got it" and sends it back, and my phone unboxes it.
4. The server packs a new message for my friend, and my friend's phone unboxes it.

## Why this matters for security

Each layer has its own attacks. Faking IP addresses and flooding a server (DDoS) are layer 3. Port scanning is layer 4. Stealing a login token to hijack a session is layer 5, and that's probably how my own Discord account was taken over. Phishing and website attacks are layer 7.

## Mistakes I made while learning

- I thought the MAC address decided the final destination. It's the IP address. The MAC address is only the next device.
- I thought the network layer finds the IP address. DNS does that. The network layer writes the address on the message, and routers use it to choose the path.
- I asked whether encryption belongs to the Session layer. The textbook answer is Presentation (layer 6), though real life is messier because HTTPS (TLS) doesn't fit the model perfectly.
