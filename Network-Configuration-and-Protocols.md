# Network Configuration and Protocols

Systems nowadays are interconnected globally through the Internet. We can instantaneously connect to a server in Asia or America. These relies on having dedicated hardware equipments to physically connect systems (such as network cards, routers, switches, access points), network protocols to ensure logical connection and client and server applications that enable users to work, communicate, entertain in the global network.

In this section we show the common ways of investigating the network configuration of Linux systems, updating the configuration and using it to access and provide services in the network. We use tools for configuring and investigating the nework and actual client or server applications that are used to directly benefit the user.

## Contents

* network interfaces, virtual network interfaces
* network configuration, configuration types
* DHCP
* iproute2, netstat, nmap, ethtool, arp
* ping, traceroute
* DNS, host
* SSH, ssh, scp, ssh key authentication
* HTTP, wget, curl
* digital certificates
* firewalls, iptables

## Demos

Show network configurations, show services

Check public IP address

Download with wget, download with curl, show certificates

Do SSH connections

## Tasks

### Network Configurations

Configure dummy0

Configure connection between VMs

Configure connection without mask

Configure connection with different masks

Configure connection with interface down

Configure multiple addresses on interface

### Network Services

Configure connection between two virtual machines using netcat

Open simple HTTP server

Check bandwidth

Use iperf

### SSH

connect through SSH

public key configuration for SSH connection

using scp to copy
