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

### More specific: ARP
Actually, when you want to send any message in your network you send it to your router, not just internet messages. Your router has a local file saved which lists all of the IP addresses in your local network as well as other data (MAC/Physical address) which helps it communicate to the right device. It uses something called the Address Resolution Protocol (ARP) to find this information within your network so it can do it’s job.

***

# Exercises
> 1) You can find the local IP address of your computer using the `ipconfig` command (in windows) in the command prompt. You can find the External IP address of your local network by visiting a website such as https://www.whatismyip.com/ .
> Check the local IP address of your computer (and another computer if available), Then check your External IP address on both your computer and another device (such as your phone). Note that your local IP address will be different on both devices, but your External IP address will be the same.

> 2) You can actually read the contents of the router file - known as your router’s ARP Table - using the `arp -a` command in the windows command prompt. Do this and take a look at the table - the entries represent all of the devices on your local network.
