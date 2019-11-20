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

The `dummy` kernel module allows use to create virtual network devices for testing. They have no impact on actual network connectivity so they make the perfect playground. Create two `dummy` interfaces using the command:

    sudo modprobe dummy numdummies=2

List all network interfaces and find the names of the `dummy` interfaces.

Add address `1.1.1.1/24` on the first dummmy interface. Add address `2.2.2.2/24` on the second dummy interface. Add new addresses of your choice on each dummy interfaces. Put interfaces up.

Remove on IP address from each dummy interface. Put interfaces down. List interfaces.

Remove the dummy interfaces by removing the `dummy` kernel module:

    sudo modprobe -r dummy

List all network interfaces and notice the `dummy` interfaces are no longer present.

We want to make a connection between the two VMs. The interfaces `enp0s9` in each virtual machine (`tom` and `jerry`) are virtually connected.

Add the address `4.4.4.1/24` to the `enp0s9` on `tom` and the address `4.4.4.2/24` to the `enp0s9` on `jerry`. Put the interfaces up and use `ping` to see if a connection is enabled.

We will use the `enp0s9`-based connection between `tom` and `jerry` for the scenarios below.

Please bear in mind the following **common pitfalls** when doing network configuration:
  * configuring the IP address on the interface but omitting the network mask (i.e. using `4.4.4.1` without using `/24`)
  * configuring IP addresses but using differing masks on connected peers
  * configuring the IP address on the interface but omitting to put the interface up
  * configuring multiple IP addresses on the interface when only one is required

### Network Services

`netcat` is a swiss army knife for low-level network operations. We can use `netcat` to create a simple connection between two peers. Run `netcat` in server (i.e. _listening_ mode) on `tom` and then connect using `netcat` in client mode from `jerry`. Exchange some messages between the two.

More than netcat we can run a web server. Run a web server on `tom` using the command:

    python3 -m http.server

The use `wget` to get the main web page from `jerry`.

Install and use `speedtest-cli` to find out the download and upload speed for your Internet connection.

The find the network bandwidth between two peers we can use the `iperf` tool. Run `iperf` in server mode on `tom` and in client mode on `jerry` and see what is the network bandwidth between the two virtual machines.

### SSH

Connect through SSH from `student@tom` to `student@jerry` and viceversa.

Create an SSH private/public key in `student@tom` and one in `student@jerry` and configure them to allow public key authentication in both directions.

Use `scp` on `student@tom` to download a file from and upload a file to `student@jerry`.
