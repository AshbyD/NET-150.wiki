**Lab 1-1: Network Connectivity Testing**
In this lab, I used the ipconfig command and a few other commands to find the IP addresses and other important information of different organizations and networks. I didn't run into any problems with this lab (I hope), but I was unable to tinker with the VM settings since I'm working from my personal computer with viewportal. Important commands I used were ipconfig, which brought up the information for my computer, but more importantly you can tack on /all at the end to get far more information. Ping is another useful command that can send packets to a website or IP address and check if they are received, as well as providing how long it took. Another useful command is tracert, which can show you the route and how many 'hops' information you send to a given target is. The last command we used was nslookup, which can show you the address and default server of your own computer, as well as the addresses for other sites you put in.


**Lab 2-1: Intro to Packet Tracer**
In this lab, I set up a small network of 6 PCs and 2 switches, connected them, and then pinged one of the computers from another computer. Overall this was pretty simple. I simply selected end devices and placed the PCs, then selected switches and placed the switches. After that, I connected them with direct copper wires 3 and 3 to the switches, and then I connected the switches with cross over copper wire. I made sure to use fast ethernet cables while connecting the PCs and gigabit ethernet when connecting the switches. After that, I selected PC 0 and went to config to set the IP address for fast ethernet, and then I went to desktop and command prompt to ping PC 1.


**Lab 2-2: Observing LAN Activity**

Important Commands: 

arp -d  |  Dumps cache for ARP

arp -a  |  Finds MAC of gateway

getmac  |  Finds MAC of PC / NIC

The MAC address is the computer's physical address, which is really important when sending or receiving information. Without it, you would only be able to get information or messages to the network using the IP address, and then you would have to send it to every device on the network, as you have no way of identifying the correct destination device. There are a lot of different MAC addresses you need to know when scanning pings, including the source, destination, and gateway MAC addresses. 

Wireshark is a bit complicated, but starting and using captures is pretty simple. Simply right clicking the one you want to use (in this case, the ethernet connection) allows you to start a capture. The red square on the top left stops a capture. You can even search for things specifically using the search bar on top, but for some reason searching ICMP did not show me any results until I searched it in lowercase. Maybe it just doesn't take uppercase as a search parameter?