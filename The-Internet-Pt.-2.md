# The Internet Pt. 2 - Messages (TCP/UDP)
We now know that we can communicate between computers using messages that are send to a destination ip address and port, but how does your computer actually interpret that data, and what even is a 'message' anyway?

# TCP/UDP
In many ways computers are dumb. Your computer can’t receive custom data and interpret it in any useful way without telling it exactly how. A logical construct that outlines the rules for how data should be sent and interpreted is called a **protocol**.

**A protocol is not a piece of software**, it’s simply a set of rules that say: “I expect data to be sent in exactly this way. If you send me data in this way I can do something with it, otherwise I have no idea”.

When a message is sent over a network (WAN or LAN), it is called a packet. You can think of a packet as an envelope with a letter in it. There is an address on the envelope - This address contains both the IP address of the recipient as well as the port on their computer that you want to send the mail to. 

In the case of computers, in order for your computer to handle a packet it needs to know more than just the address. It needs to know things like: “how large is the letter inside the envelope?”, “If there are multiple letters, which order in the sequence is THIS letter?”, and even: “How many words is this address printed on the envelope?”.

The rules that govern the format of all of this meta-information is a protocol. Specifically, there are TWO protocols that are used to transmit packets over a network: the aptly-named Transmission Control Protocol (TCP) and the dumbly-named User Datagram Protocol (UDP). Thankfully for our purposes you only need to think about TCP, as this is the protocol that the vast majority of relevant services use to communicate.

With software such as Wireshark you can actually capture the packets that are being sent over your network and view them. For example, here is a captured TCP packet - can you tell which service this packet is communicating with?

![](https://github.com/BenPetkovsek/Development-Course/blob/main/img1.png)

If you said HTTP you’d be right - even without seeing the ‘http’ spelled out here we know that this TCP ‘envelope’ is holding some kind of web request ‘letter’ because its destination is port 80, the default http port. If the destination port was 22 we would know that the TCP envelope (packet) was holding an SSH letter.

### :sparkles:Fun Fact: VPN’s & ARP Spoofing:sparkles:
With clever manipulation of the ARP table, an attacker can actually make the network think their computer is the router. All packets on the network then go through their computer where they can view them like we just did above, and then they are sent to the router as normal, so you don’t notice a difference. This is called a Man In The Middle attack in general, or ARP Spoofing attack in this specific case.

This is why it can be dangerous to connect to public Wi-Fi at a starbucks or library, and why VPN’s help keep you secure - even if an attacker can look at your traffic it will all be encrypted, so they can’t actually read it.


# The "Letter"
So, if TCP is the envelope protocol - what’s the letter? Another protocol of course! Specifically, it would be more correct to say: “Data formatted according to another protocol”.

This is where it starts to come back around: The TCP envelope helps in getting our message TO the correct service (program) running on the destination server (computer). Now that it has reached the service, that service opens the envelope and now needs to be able to read the letter.

In order to read the letter, that letter needs to be formatted EXACTLY how the service expects it to be formatted. To do this, every service that runs on your machine has its own protocol for interpreting data that gets sent to it. SSH has a protocol, FTP has a protocol, Minecraft servers have some kind of protocol, HTTP has a protocol.

It’s actually right there in the name: HTTP means “Hyper Text Transfer Protocol”. From this we can see that whenever we want to send data to a webserver, we need to send that data in a very specific format according to whatever the HTTP protocol expects, specifically to port 80 on the destination machine.

In fact, if you want you can go read the actual HTTP protocol. Like we said, protocols aren’t software - they’re just rules. Some human at some point had to actually write out the rules so people could implement them - and here they are: https://www.rfc-editor.org/rfc/rfc9110.html

You definitely CAN read those rules and learn how to implement HTTP, but you don’t have to (and probably shouldn’t)



