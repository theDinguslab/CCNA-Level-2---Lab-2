For use with any Cisco Network Appliance running K9 Cryptography (run SHOW VER to find this out)

Full configuration files for Cisco CCNA lab consisting of two switches and a router. One acting as a basic layer two switch with segmented VLANS, management SVIs & spanning tree protection,
and another layer three switch connected to it with an etherchannel 2-cable port link between them for physical failover.

Router provides DHCP pools for both VLANS and uses router-on-a-stick topology and command structure to route traffic between them.

WIll need access to Cisco CLI to implement. Best recommendation is a terminal emulator (Putty, Tera Term, MobaXTerm) connected via serial cable to console port.

Tested and verified as of December 1, 2026
