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

Server program is coded in python this is possible because communication between the client and the server is done via JSON 

### Libraries
* Flask

### Breakdown
When the server program is run, it listens for traffic over port 3000. The program has several API endpoints, and depending on the request the program will run a particular endpoint to communicate with the mongoDB.

### Endpoints
/login - checks the database for an existing unity authentoken. if found it returns the username/display name and the user settings
/Stats - if singed in, returns the statistics for a given authentoken
/Saved - returns saved workout list
/Generate - returns a generated workout list

### Usage
To run the Server, navigate to the server program location in the terminal, and enter the command: "python api.py"
API endpoints are located at http://"public_ip":3000/endpoint

## Client program

### Libraries
* System
* System.Net.Sockets
* System.Text
* Unity System
* Unity web request

### Tools/extensions
* C# Dev Kit
* NetStat

### Breakdown
The client program is attached to an empty object. The first thing it checks is if the user is logged in, if not, it uses unity services to log the user in/generate a user Authentoken. That token is then packaged into a unity web request in a JSON format. and sent to the APIURL. It waits for a response and parses the desired data.



