## Fixed

- **The Home Assistant app starts after the update from 0.31.** 0.32.0 refused the `homeassistant.state` that 0.31 left, and didn't start until it was removed. Now it's replaced, with a warning in the log. Home Assistant sees a new device, as the notes of 0.32.0 say: when it asks, choose to overwrite the old one, or add it and remove the old one.

## Changed

- **The report has its colours of things.** Zones, tasks, hosts, MACs, interfaces, objects and addresses each have their own colour, on the page, in the terminal and in the pictures, in light and dark. A name inside a sentence takes its colour too, as `answered by the resolver lan`. Green, amber and red say how a line goes, as before.

The changes of 0.32 are in [0.32.0](https://github.com/miguelangel-nubla/ipv6ddns/releases/tag/v0.32.0), with what to do before updating from 0.31.

## Changelog

* 6adaf04 rust: the report is built of typed parts, each with its role, zone, task, host, MAC, interface, object or address, and each has its own colour of a new palette, in the page, the terminal and the pictures; events, warnings and discovery's origins keep their parts, not text, so a name inside a sentence is coloured too, and the page's classes are made from the colour table
* ef3ce5d rust: a state file of 0.31, an identity with no MAC, is replaced by a new one, with a warning, as 0.32 refused it and the Home Assistant app didn't start after the update; the device is a new one to Home Assistant anyway
* 4832f76 0.32.1, with the crates' hash for Nix

