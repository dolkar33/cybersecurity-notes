# Networking Basics: DNS, IP, Ports, VPN and Firewalls

These are my notes from learning networking for the first time. 

DNS stands for Domain Name System. It turns a website name like `youtube.com` into an IP address. Computers find each other using numbers, but people can't remember numbers, so DNS does that part for us.

My device doesn't know the answer by itself. It asks a DNS server, usually run by my ISP. If that server doesn't know, it asks other servers, each one pointing closer to the one that does. The answer gets saved for a while so the next visit is faster.

## IP address

An IP address is a number that identifies a device on a network, like `192.168.1.5`. I used to think only servers had one, but every device has its own: my phone, my laptop, my router, and every website's server.

There are two kinds. A private IP is used inside my home network. A public IP is what websites see from outside, and my whole home usually shares one.

## Port

If the IP address is the building, the port is the door. The IP address finds the device, and the port tells it which service should get the data. HTTPS uses port 443, and plain HTTP uses port 80.

## TCP and UDP

TCP checks that every piece of data arrived and resends anything that got lost. It's used for websites, email, and messages. UDP skips the checking and is faster, so it's used for video calls and games.

## VPN

A VPN makes an encrypted tunnel from my device to a VPN server, and my traffic goes through it. My ISP can only see that I'm connected to the VPN, not which sites I visit. Websites see the VPN's IP address instead of mine. It's useful on public wifi, and companies use it so employees can reach work systems from home.

It doesn't make me anonymous, though. I'm trusting the VPN company instead of my ISP, and it doesn't protect me from phishing.

## Firewall

A firewall decides which traffic is allowed in or out, using rules about IP addresses, ports, and protocols. A rule might say "allow port 443" or "block this IP address." The safest setup is to block everything by default and only open the doors that are needed.

A firewall has limits. If traffic comes through an allowed door and looks normal, it can get in. That's why defenders also use logs and alerts to catch strange behavior inside.

## Something I tried

I ran this in my terminal:

```
ping -c 3 example.com
```

It found the IP address with DNS, sent three small test messages, and showed that all three came back with no loss. The replies took between 8 and 90 milliseconds. Ping doesn't use ports, and some firewalls block it on purpose, so no reply doesn't always mean a site is down.
