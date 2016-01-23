Welcome to the lvm-openstack-adapters wiki!

###Where do I find a basic manual?

Please refer to the README.md file of the project to get instructions on how to build and use the LVM Openstack adapters.

###What adapters are provided
* Virtualization adapter
* Storage Adapter

###What OpenStack platforms have been tested?

IBM Cloud OpenStack Services(ICOS), SUSE OpenStack Cloud, DevStack

###What if I get errors during the maven build? 
Make sure you're using [Apache Maven 3.0.5](http://archive.apache.org/dist/maven/maven-3/3.0.5/binaries/) (does not work with maven 2.x or 3.3.x) and [Java jdk 1.6](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html#jdk-6u45-oth-JPR). 

###How do I test this out?

Instructions for setting up an OpenStack test environment are beyond the scope of this project, but you basically just need a standard OpenStack platform (preferably one of the tested ones mentioned above!). One thing to note about network configuration is that LVM expects the internal IP addresses of the VMs to match the external IP addresses and be (DNS) resolvable. 

For example on the host **os-48-168-222** if I type: 
ifconfig, we see the configured IP is 10.48.168.222:

`eth0      inet addr:**10.48.168.222 ** `

On the LVM host if I ping os-48-168-222, it resolves to the same IP address:

`PING os-48-168-222  (**10.48.168.222**) 56(84) bytes of data.`
`64 bytes from os-48-168-222 (10.48.168.222): icmp_seq=1 ttl=63 time=0.657 ms `


