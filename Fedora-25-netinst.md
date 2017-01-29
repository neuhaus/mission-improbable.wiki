# Fedora 25 netinst

##  Steps (on Ubuntu 16.04)
* install: qemu-kvm, virt-manager
* `newgrp libvirtd` (or log out and back in)
* `virt-manager`
* do the partitioning. I chose 1GB RAM
* pick a base environment
  * minimal installation
* pick Extensions for the chosen environment
  * guest agents
  * Standard
  * C development tools and libraries (gcc, ...)
  * development tools (git, ...)
* start the installation
* set a root password
* create a user, make him administrator.
* reboot
* dnf update
* dnf install java-1.8.0-openjdk android-tools openssl-devel
* dnf install torsocks
