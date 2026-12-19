COMPUTER NETWORKS LABORATORY Experiments 1 to 3 ===================

This repository contains the first three experiments from the Computer
Networks Laboratory.

EXPERIMENT 1: IDENTIFICATION OF NETWORK HARDWARE AND NETWORK TROUBLESHOOTING

Aim: To identify standard network hardware components such as NICs,
switches, routers and cables, and to use network configuration and
diagnostic commands to troubleshoot connectivity issues in a small
office network.

Objectives: - Identify the functions of a Network Interface Card (NIC),
switch, router and Ethernet cable. - View the IP configuration of a
Windows computer. - Use basic network configuration and diagnostic
commands. - Test connectivity and identify common network problems.

Hardware and Software Requirements: - NIC (Network Interface Card):
Provides a computer with a wired or wireless network interface. -
Network switch: Connects multiple devices within the same Local Area
Network (LAN). - Router: Connects different networks and commonly
provides access to the Internet. - Ethernet cable (Cat5e/Cat6): Carries
data between computers, switches and routers. - Computer with Windows
10/11. - Command Prompt (CMD).

Important Commands: - ipconfig — Displays basic IP configuration. -
ipconfig /all — Displays detailed adapter configuration, MAC address,
DHCP and DNS information. - ping 127.0.0.1 — Tests the local TCP/IP
stack. - ping 192.168.1.1 — Tests connectivity to the default gateway. -
ping 8.8.8.8 — Tests reachability to an external IP address. - nslookup
google.com — Tests DNS name resolution. - tracert google.com — Displays
the route to a destination. - getmac — Displays MAC addresses of network
interfaces.

EXPERIMENT 2: DNS-BASED CLIENT-SERVER APPLICATION USING SOCKET PROGRAMMING

Aim: To develop a DNS-based client-server application that accepts
domain name queries, resolves them to IP addresses, and returns the
results to clients using socket communication.

Learning Objectives: - Understand DNS and its role in translating domain
names into IP addresses. - Understand client-server communication using
TCP sockets. - Create a server that accepts domain-name queries and
resolves them. - Create a client that sends a query and displays the
server’s response.

Files: - dns_server.py — Creates a TCP server, receives a domain name,
resolves it using socket.gethostbyname_ex(), and sends the IP address
result to the client. - dns_client.py — Connects to the server, accepts
a domain name from the user, sends the query and displays the response.

Execution Procedure (Windows): 1. Create a folder named
ComputerNetworksLab. 2. Save the server and client programs as
dns_server.py and dns_client.py in that folder. 3. Open Command Prompt
and navigate to the folder. 4. In the first Command Prompt window, run:
python dns_server.py 5. Keep the server running. 6. Open a second
Command Prompt window and navigate to the same folder. 7. Run: python
dns_client.py 8. Enter a domain name such as www.google.com. 9. Observe
the IP address or error displayed by the client. 10. Run the client
again with other domain names if required.

The server uses 127.0.0.1 and port 5000. The actual IP address returned
may differ depending on DNS responses, location and time.

EXPERIMENT 3: UDP CLIENT-SERVER APPLICATION

Aim: To develop a connectionless client-server application using UDP
sockets to exchange messages between clients and servers, simulating
applications such as online gaming or real-time communication.

Server Algorithm: 1. Start the server program. 2. Create a UDP socket
using AF_INET and SOCK_DGRAM. 3. Bind the socket to IP address 127.0.0.1
and port number 12345. 4. Wait for a datagram from a client using
recvfrom(). 5. Decode and display the received message and client
address. 6. Prepare a response message and send it to the client using
sendto(). 7. Repeat the receive-and-reply process.

Client Algorithm: 1. Start the client program and create a UDP socket.
2. Specify the server address and port number. 3. Read a message from
the user. 4. If the message is ‘exit’, stop the loop. 5. Encode and send
the message using sendto(). 6. Receive the server’s response using
recvfrom() and display it. 7. Repeat until the user enters ‘exit’, then
close the socket.

Files: - udp_server.py — Receives client messages and sends a reply. -
udp_client.py — Sends user-entered messages to the server and displays
its response.

Execution Procedure (Windows): 1. Save the server program as
udp_server.py. 2. Save the client program as udp_client.py. 3. Open
Command Prompt and navigate to the experiment folder. 4. In the first
Command Prompt window, run: python udp_server.py 5. Open a second
Command Prompt window, navigate to the same folder and run: python
udp_client.py 6. Enter a message such as Hello Server. 7. Observe the
received message in the server window and the reply in the client
window. 8. Enter exit to terminate the client.

The UDP server and client use IP address 127.0.0.1 and port number
12345.

Important Socket Functions: - socket.socket() — Creates a new socket. -
AF_INET — Specifies IPv4 addressing. - SOCK_DGRAM — Specifies datagram
communication, which is used by UDP. - bind() — Associates the server
socket with a local IP address and port. - sendto() — Sends a datagram
to a specified destination address. - recvfrom() — Receives a datagram
and returns the sender’s address. - encode() / decode() — Converts
between strings and bytes. - close() — Closes the socket.

GENERAL NOTES

-   These experiments use Python.
-   Run the server program first, then run the client program in a
    separate Command Prompt window where applicable.
-   Keep the server terminal open while testing the client.
-   Use the file names shown above when saving the programs.
-   The program source files (dns_server.py, dns_client.py,
    udp_server.py and udp_client.py) should be added separately to the
    repository.

Source: Computer Networks Laboratory Manual, Experiments 1 to 3.

