*This project has been created as part of 42 curriculum by ataan.*

# Description

This project is meant to introduce you to the basics of networking. The following concepts are covered:
	- IP address
	- Host address
	- Network address
	- Subnets
	- Subnet Masks
	- CIDR notation
	- Switches (L2 switches)
	- Routers
	- Internet routing.

The project consists of 10 levels increasing difficulty as you progess. Here is a breif description of each of them:

## Level 1: 
	For direct connections, computers must be in the same network. since one host config is fixed, and the subnet mask is fixed, choose another IP address within the same network. Avoid boradcast and network addresses (all zeros and all ones)

## Level 2:
	Same as level one, but this time the subnet masks are provided in 2 different formats.
	Also 127.x.x.x is a loopback address

## Level 3:
	This level introduces a switch.  
	on switch S: pass to all connections
	on a switch, all interfaces should be on the same netwrok

## Level 4:
	Now we have a router. each interface on a router should be a separate subnet. 

## Level 5:
	Routing Table: when the destination doesnt match any interface, the routing table is used
	'default' route is the same as '0.0.0.0/0'
	route should point to the IP of the relevant router interface

## Level 6:
	DO NOT use default routes on the internet
	8.8.8.8 is somewhere on the internet 

## Level 7:
	Two routers, 3 subntes. same rules apply :)

## Level 8:
	More subnets! There are 2 southbound subnets that should match one route on the internet router

## Level 9:
	Have FUN

## Level 10:
	Be smart and do not be afraid to use very different IP addresses for different subnets :p

	

# Intructions

## how to run training interface
	- Download and unzip the material available in your project page.
	- Open Index.html
	- For training mode, use your intra ID
	- For evaluation, leave the field empty
	- Edit the fields available for editing so that you can acheive the goals listed on top of the page
	- Press "check again" to verify your work
	- Check for errors in the error log section in the right down corner.
	- Once you complete a level successfully, you can proceed to the next one.

## how to export configuration
	Use "Get my config" button to download a copy of your solution in json format. You need to submit that in order to pass the project.
	
## submission requirements
	To submit this project, you need to collect 10 exported configuration files. Save them at root of your repository.

# Resources

## TCP/IP addressing
	https://www.geeksforgeeks.org/computer-science-fundamentals/what-is-an-ip-address/
	https://www.geeksforgeeks.org/computer-networks/what-is-a-loopback-address/
## subnet mask
	https://www.geeksforgeeks.org/computer-networks/role-of-subnet-mask/
## default gateway
	https://www.geeksforgeeks.org/computer-networks/default-gateway-in-networking/
## routers and switches
	https://www.geeksforgeeks.org/computer-networks/difference-between-router-and-switch/
## OSI layers
	https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/