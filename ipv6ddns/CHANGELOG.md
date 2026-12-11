## Changelog

* b9e5bb1 nix: the router module's from option keeps the plugin's keys to the addresses of ipv6ddns's machines, OpenSSH's from=; the VM test takes the key from the machine by both its addresses and refuses it from the client
* 280aaa3 plugins: own_addresses reads a router's own addresses, MikroTik's by its API and Linux's and FreeBSD's over SSH, each at the MAC of its interface or, for one with none as WireGuard and PPPoE, at a virtual MAC of virtual_macs; one the router no longer lists goes at once, and a filter takes them by reported.from: addresses
* c85a3b9 0.33.0, with the crates' hash for Nix
