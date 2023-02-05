# The Internet Part 1 - Networks, IP, Routers, and Ports

## The Internet
It’s important to understand that the internet is simply ~~a series of tubes~~ a collection of computers that are able to send messages to each other. They do this over wires, through the air, under oceans, through outer space…etc. It's easy to view "The Internet" as a THING, but it really just describes the fact that we've found ways to allow every computer in the world to talk to each other.

## Networks
A network is a group of computers that are connected in some way and can all communicate with each other. For our purposes you need to care only about two kinds of networks: Wide Area Networks (WAN’s) and Local Area Networks (LAN’s). 

The Internet is a WAN. All of the computers in your household (including your phones, smart TV, Alexa, smart fridge…etc) are a part of the same LAN. Your LAN devices can communicate with each other WITHOUT travelling over the internet, because they’re all connected to each other directly (via Wi-Fi). 

## IP Addresses
Every device which connects to a network is given an IP address. This IP address is essentially like a home address. When one device wants to communicate with another it sends a message and includes the IP address of the destination device.

It’s important to note that there are INTERNAL and EXTERNAL IP addresses. Each device on your local network has an IP address that maps it within your local network, and your entire local network has ONE external IP that is the address of your local network within the internet as a whole. 

Local IP addresses are unique WITHIN each local network, but not BETWEEN them. That’s why you should avoid disclosing your external IP to strangers on the internet, but it isn't usually dangerous if you show them your internal address.

## Routers
The router in your house is the ‘bridge’ between your LAN and the big WAN that is the internet. Your router is actually just a computer which exists on your LAN. When you want to access the internet (ex. By visiting a webpage) your computer sends a message to the IP address of your router, and then your router sends a message over the internet to the IP address which corresponds to the computer that the website is hosted on.

In your network your router is referred to as the Gateway. You'll likely see that the default Gateway/router IP address is 192.168.0.1 when doing the exercises for this section.

At this point we can refine the definition of what the internet is: a huge collection of interconnected NETWORKS - your local area network is connected to the internet at one point, your router. Billions of other local area networks do the same thing and make up the internet.

### :eyeglasses:More specific: ARP:eyeglasses:
Actually, when you want to send any message in your network you send it to your router, not just internet messages. Your router has a local file saved which lists all of the IP addresses in your local network as well as other data (MAC/Physical address) which helps it communicate to the right device. It uses something called the Address Resolution Protocol (ARP) to find this information within your network so it can do it’s job.

## Clarification: The Internet is NOT made up of websites
**The internet isn’t made up of websites.** This is a _SUPER IMPORTANT DISTINCTION_ that you must learn, or things will get very confusing as you enter your career. The internet is a collection of connected computers which are all running programs on them. When you visit a website, you’re essentially accessing the ‘website’ program on that computer THROUGH the internet.

When you want to join your friend’s minecraft server you’re accessing the ‘minecraft server’ program running on their computer through messages that are sent over the internet. Any computer can run any number of programs that are accessible through the internet. 

There are built-in programs that come with almost every computer such as SSH (secure shell - allows you to login and control a computer remotely), FTP(file transfer protocol - self explanatory)…etc that can run at the same time as any other program.

HTTP and HTTPS are programs which run on a computer and are able to handle specific types of messages in order to communicate and display webpages and related functions.

## Ports
Now that we know that a computer can run lots of different internet-connected programs at the same time, how do we actually differentiate between them? How do I specify that I want to send a message to my friend’s minecraft server program instead of their SSH program or http website they’re hosting all on the same computer?

The answer is ports - you can think of a port as a doorway into a specific program running on your computer. All programs that run on your computer that want to communicate with ANY other computer or device must first open a port on your computer to communicate through.

Your computer has 65535 available ports. The first 1000 ports are reserved by your operating system in order to run default services.

Keep in mind that ports are important for ALL network communications, not just the internet. If you want to communicate with a program on a computer only within your local network, you must still communicate through ports.

Another word for a program running on a port is a ‘service’ - ex. The default port for the HTTP service is 80. The default port for the https service is 443. The SSH service runs on port 22 by default.
The default minecraft server service runs on port 25565

When we want to communicate with another computer, the message must include the destination IP address AND the destination port on that device. this is usually done in the format <IP>:<Port> ex. 127.0.0.1:80.

### :eyeglasses:More Specific: Why 65535 ports?:eyeglasses:
The protocol that handles network traffic allocates 16 bits to ports: 216 = 65536 (ports start at 0)

***

#  :anchor:Exercises:anchor:
> 1) You can find the local IP address of your computer using the `ipconfig` command (in windows) in the command prompt. You can find the External IP address of your local network by visiting a website such as https://www.whatismyip.com/ .
> Check the local IP address of your computer (and another computer if available), Then check your External IP address on both your computer and another device (such as your phone). Note that your local IP address will be different on both devices, but your External IP address will be the same.

> 2) You can actually read the contents of the router file - known as your router’s ARP Table - using the `arp -a` command in the windows command prompt. Do this and take a look at the table - the entries represent all of the devices on your local network.

> 3) You can list all of the open ports on your computer by using the `netstat -aon` command in the windows command prompt. Use this command and take a look at all of the open ports (you can ignore entries marked as 'UDP'). Don't worry too much about any of the specifics, just get a sense of how many are open. If there are any open ports with a number below 1000, search for the number here: https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers and see which service is running on them (for example, port 445 is likely open).
