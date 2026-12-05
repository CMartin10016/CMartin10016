## Lab 12

- Name: Connor Martin
- Email: martin.782@wright.edu

Instructions for this lab: https://pattonsgirl.github.io/CEG2350/Labs/Lab12/Instructions.html

## Part 0 Answers:

Each part has its own branch consisting of the work in that part as well as all previous parts. Branches will be created for each part and then merged after completion.

## Part 1 - Networking Basics

### Linux Network Command Cheat Sheet

| Command                                                | Description | Resource |
|--------------------------------------------------------|-------------|----------|
| `hostname`                                             |  Display or change the name of the system's host           | [man page for hostname](https://man7.org/linux/man-pages/man1/hostname.1.html)         |
| `ipconfig` (Powershell)                                   |  Displays information about network/IP configuration           | [Website that describes more commonly used commands for powershell](https://www.pdq.com/blog/what-is-the-powershell-equivalent-of-ipconfig/)         |
| `ifconfig`                                             |  Displays information about network/IP configuration           | [Describes the purpose of ipconfig](https://www.scaler.com/topics/ipconfig-command-in-linux/)         |
| `ip a`                                                 |  Shows all IPs associated with the network's devices           | [Guide for the ip command](https://www.geeksforgeeks.org/linux-unix/ip-command-in-linux-with-examples/)         |
| `route`                                                |  Shows/edits network routing           | [Guide for the route command](https://www.geeksforgeeks.org/linux-unix/route-command-in-linux-with-examples/)         |
| `iptables -L`                                          | Lists all current firewall rules            | [Guide for using iptables](https://www.geeksforgeeks.org/linux-unix/iptables-command-in-linux-with-examples/)         |
| `Invoke-RestMethod ifconfig.me` (Powershell)              |  Returns user's public IP           | [Explains how to use this specific command](https://docs.ipconfig.io/guides/get-your-public-ip-in-powershell)         |
| `curl <IP_or_hostname>`                                | Fetches data from server given            | [Guide on how to use curl](https://www.geeksforgeeks.org/linux-unix/curl-command-in-linux-with-examples/)         |
| `curl ifconfig.me` OR `curl ipinfo.io`                 | Gets user's public IP            | [Explains how to use curl to get IP](https://linuxconfig.org/how-to-use-curl-to-get-public-ip-address)         |
| `ping <IP_or_hostname>`                                | Sends a test message to a server            | [Guide for using ping](https://www.geeksforgeeks.org/linux-unix/ping-command-in-linux-with-examples/)         |
| `nslookup <IP_or_hostname>`                            | Fetches DNS server info            | [Explains how to use nslookup](https://www.relianoid.com/resources/knowledge-base/misc/nslookup-command-cheatsheet/)         |
| `traceroute <IP_or_hostname>`                          | Prints the route taken by packets            | [Manual documentation for traceroute](https://www.ibm.com/docs/en/aix/7.2.0?topic=t-traceroute-command)         |
| `tracert <IP_or_hostname>` (Powershell)                | Prints the route taken by packets (powershell equivalent)            |  [Guide on using tracert](https://support.microsoft.com/en-us/windows/experience/how-to-use-tracert-to-troubleshoot-tcp-ip-problems-in-windows)        |
| `netstat -an \| grep ESTABLISHED`                       | Shows established TCP connections            |  [Cheatsheet for using netstat](https://linuxize.com/cheatsheet/netstat/)        |
| `nmap -p <IP_or_hostname>`                             | Scans network for all hosts            | [nmap man page](https://linux.die.net/man/1/nmap)         |
| `tcpdump -i <networkinterface> -n host <IP_or_hostname>` | Analyze ongoing network traffic         |  [Guide to using tcpdump](https://www.redhat.com/en/blog/introduction-using-tcpdump-linux-command-line)        |


### Network Info

### Network Info for Windows on WSU_Secure

1. Insert image or code block containing a summary of the system's network information.

PS C:\Users\1n21g> ipconfig

Windows IP Configuration


Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Ethernet adapter Ethernet 2:

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::2e43:fdb6:9dfc:326c%10
   IPv4 Address. . . . . . . . . . . : 192.168.56.1
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . :

Wireless LAN adapter Local Area Connection* 1:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Local Area Connection* 2:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : wright.edu
   Link-local IPv6 Address . . . . . : fe80::6e8a:773:901f:3c86%4
   IPv4 Address. . . . . . . . . . . : 10.17.219.143
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Default Gateway . . . . . . . . . : 10.17.0.1

Ethernet adapter Bluetooth Network Connection:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

2. Use the network info and other commands to fill in the following table for the system's network information:

| Setting                                           | Value |
|---------------------------------------------------|-------|
| Hostname of the device                            | workcomputer      |
| MAC address of the NIC                            | 28:6B:35:E3:87:53      |
| Private IPv4 address                              | 10.17.219.143      |
| Subnet mask                                        | 255.255.0.0      |
| Gateway address                                    | 10.17.0.1      |
| DHCP enabled? (y/n)                                | y      |
| DHCP address (if yes)                              | 10.17.0.2      |
| DNS server address                                 | 130.108.128.200      |
| Public IPv4 address for devices on network         | 130.108.104.152      |

### Network Info for AWS Instance with Elastic IPv4 Address on an AWS VPC (Virtual Private Cloud)

1. Insert image or code block containing a summary of the system's network information.

ubuntu@ceg2350-sandbox:~$ ifconfig
enX0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 9001
        inet 10.0.0.25  netmask 255.255.255.0  broadcast 10.0.0.255
        inet6 fe80::15:6bff:fe6b:fd7d  prefixlen 64  scopeid 0x20<link>
        ether 02:15:6b:6b:fd:7d  txqueuelen 1000  (Ethernet)
        RX packets 8312  bytes 3311508 (3.3 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 6860  bytes 720608 (720.6 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 220  bytes 21792 (21.7 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 220  bytes 21792 (21.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0  

3. Use the network info and other commands to fill in the following table for the system's network information:

| Setting                                           | Value |
|---------------------------------------------------|-------|
| Hostname of the device                            | ceg2350-sandbox      |
| MAC address of the NIC                            | 02:15:6b:6b:fd:7d      |
| Private IPv4 address                              | 10.0.0.25      |
| Subnet mask                                        | 255.255.255.0      |
| Gateway address                                    | 10.0.0.1      |
| DHCP enabled? (y/n)                                | n      |
| DHCP address (if yes)                              | N/A      |
| DNS server address                                 | 112.45.172.35      |
| Public IPv4 address for devices on network         | 35.172.45.112      |

## Part 2 - Socket Programming

[Link to server side source code](https://github.com/CMartin10016/CMartin10016/blob/main/Lab12/EchoServer.java)

[Link to client side source code](https://github.com/CMartin10016/CMartin10016/blob/main/Lab12/EchoClient.java)

![Screenshot of successful running of and communication with server](https://github.com/CMartin10016/CMartin10016/blob/main/Lab12/EchoServer_Usage.png)

![Screenshot of successful running of and communication with client](https://github.com/CMartin10016/CMartin10016/blob/main/Lab12/EchoClient_Usage.png)

## Part 3 - Security

Screenshot of your revised Inbound Security Group rules per the lab instructions.  
![Inbound Rules for Lab 12](https://github.com/CMartin10016/CMartin10016/blob/26-lab-12---part-3/Lab12/Part%203%20Incoming%20Rules.png)

> Describe how you validated your rules are working - see instructions for validation parameters. 

Allowing SSH from WSU IPs and this computer means that they should be able to ssh in (they can) but other devices cannot (which is also true). HTTP is always allowed in and Java always works.

## Part 4 - Server Testing

### Reflection responses (see instructions for prompt):

1. **ICMP and Firewalls**: 

The AWS instance is the only one that doesn't respond to ping, indicating that its firewall refuses the packets.

2. **HTTP vs HTTPS**: 

HTTPS prints out additional lines for server TLS handshakes and identification before the website is printed, because it's secured as apposed to the unsecured HTTP.

3. **Raw Packet Capture**: 

HTTPS secures the communication by encrypting the packets, so it's impossible to read the data when viewing it that way.

4. **DNS Lookup**: 

When searching for domains from IPs, all IPs gave a name.
When searching for IPs from domain names, all domains gave at least one IP, although dns.google gave multiple IPs under the same name. This indicates that the same name can potentially refer to multiple IPs.

5. **Troubleshooting**: 

Pinging the server and attempting to grab its information with curl are ways to see if the server is truly down and what services are available.

## Part 5 - Citations / Resources

Server/Client Applications: https://www.freecodecamp.org/news/how-to-execute-and-run-java-code/
   Explained how to compile and run java code on the command line

AWS Security Groups: https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html
   Explained the purpose and meaning of firewall rules

Server Testing: https://www.cloudflare.com/learning/ssl/what-is-https/
   Explained the purpose of https and what it does
