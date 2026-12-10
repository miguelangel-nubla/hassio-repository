## Changelog

* a60996c ci: UniFi OS Server and the live tests against it run in one step, as since the runner image of 2026-11-29 the server set up in a step no longer answers in the next; its state is shown after a failure
* 0c09cef tools: unifi-os-server.sh turns UniFi OS Server's updater off, as it installs a newer UniFi OS within minutes of the first start and removes the container the live tests speak to, which failed CI's unifi-os job since 2026-12-07; the job's two steps are back
* e1a02aa 0.32.4, with the crates' hash for Nix
