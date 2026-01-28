# Overview
This page is going to cover the set up and configuration of the Caldera VM.

## Proxmox Setup Specs
- Hostname: Caldera-Reset
- Memory: 8.00 GiB
- Processors: 6 (2 sockets, 3 cores)
- CD/DVD Drive: ubuntu-22.04.5-desktop-amd64.iso
- Hard Disk: Default
- Network Device: Bridge: ITS493, Model: VirtIO (Paravirtualized,) VLAN Tag: no VLAN, MAC address: Default


## Basic VM Configuration
- Normal Ubuntu Install
- User: Caldera
- Password: Andrei15!
- IP Address: 192.168.1.3/24
- Gateway: 192.168.1.1
- DNS: 192.168.1.1

## Dependencies Installed
- Linux or MacOS operating system
- Python 3.8 (or later)
- NodeJS v16 or later (for Caldera v5)
- A modern browser
- The packages listed in the [requirements file](https://github.com/mitre/caldera/blob/master/requirements.txt)


## Caldera Installation
There are two installation options for Caldera a Concise installation or a Docker Deployment installation. For this installation we will be following the Concise installation from the Caldera documentation found [here](https://caldera.readthedocs.io/en/latest/Installing-Caldera.html). With all of the dependencies listed above installed 
