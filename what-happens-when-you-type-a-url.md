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

## Step 2: The request travels through the 7 OSI layers

The OSI model splits sending data into 7 layers, each with one job. Each layer answers one question:

- **7, Application:** What do you want? (the browser's request, DNS)
- **6, Presentation:** What form is it in, and is it locked? (format and encryption, the HTTPS lock)
- **5, Session:** Is the conversation still open? (staying logged in)
- **4, Transport:** Which door, and how careful? (port 443, TCP or UDP)
- **3, Network:** Which building? (IP address, routers)
- **2, Data Link:** Which device is next to me? (MAC address, switches)
- **1, Physical:** How does it physically travel? (wifi waves, cables, fiber)

To remember them from 7 down to 1: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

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
