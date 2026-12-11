## Changelog

* e6636fb report: names in the order of their zone's tree, a name before the names under it and the numbers in a label by their value: Fqdn's order, so a zone at a provider has example.com before 154.a.example.com, and 2.a before 154.a; the resolver's zones, the names an address went to and a certificate's names too, its addresses after them; natural is in values
* cbb8542 report: the Tasks section lists a filter's hosts, and those left, in the order of the discovery section, those with a name first and A to Z, then the others by their address, where it was by MAC; the six shown are then those with a name
* 7773507 0.33.1, with the crates' hash for Nix
