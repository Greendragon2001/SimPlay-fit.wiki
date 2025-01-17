# Server

## Server specs
CPU - Xeon E5-1410 (4 core, 8 thread)

RAM - 64 GB DDR3 1600 MHz

PSU - 2 x 350 Watt 80+ platinum

Storage - 4 x 1 TB physical disk

> Raid 5 configuration 3 TB virtual Disk, 1TB redundancy

Network - 2 x 1Gb Lan (2 separate/simultaneous networks)

OS - Windows server version 2016

## Network configuration

Rather than going through a router the server is directly connected to the modems network. This still gives the server a local IP address, but it allows us to add Port rules under the server's local IP address. There are 65535 ports accessible to the network, many of which are unused, we are currently using port 27017. Once the port rule is enabled, the firewall must be configured in order to allow traffic through the port. Windows server OS by default uses windows firewall, to modify the current rules:

* Search windows defender firewall with advanced security
* Inbound rules -> New Rule -> Select port -> Select TCP -> Input the desired port -> Allow the connection -> Select Domain, Private, Public -> Name the rule and finish
* Repeat, but select UDP instead of TCP
* Outbound rules -> New Rule -> Select port -> Select TCP -> Input the desired port -> Allow the connection -> Select Domain, Private, Public -> Name the rule and finish
* Repeat, but select UDP instead of TCP

Once the the port is open and the firewall has been disabled, any outside connection that attempts to communicate with server need only provide the public IP and the open port, from there the network will automatically forward the connection to the server.

## Server program

Server program is coded in C# in order to allow for future integration with unity. 

### Libraries
* System
* System.net
* System.Net.Sockets
* System.Text

### Tools/extensions
* C# Dev Kit
* NetStat

### Breakdown
When initialized the server creates an instance of the TCPListener class (listens for an accepts connection requests), and waits for a connection. Once a connection request is made, an instance of the TCPClient class is created and the client's data stream is collected. The information from the client is parsed/decoded, the message from the client is displayed and a response is sent to the data stream. If the client sends "end" the connection is terminated.

### Usage
To run the Server, navigate to the server program location in the terminal, and enter the command: "dotnet run"

## Client program

### Libraries
* System
* System.Net.Sockets
* System.Text

### Tools/extensions
* C# Dev Kit
* NetStat

### Breakdown
The client operates in a similar manner to the server, however instead of waiting to receive a connection, the client program makes the connection request. takes in user input, encodes into UTC-8 character stream, and passes along the message to the server for it to output.

### Usage
To run the Client, navigate to the client program location in the terminal, and enter the command: "dotnet run"
> Must run the server program first or no connection will be found

