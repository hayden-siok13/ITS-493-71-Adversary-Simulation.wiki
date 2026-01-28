# What is it?
Caldera is an adversary emulation platform designed to easily run autonomous breach-and-attack simulation exercises. It can also be used to run manual red-team engagements or automated incident response. Caldera is built on the MITRE ATT&CK framework and is an active research project at MITRE. The framework consists of two components:
1. **The core system**. This is the framework code, including an asynchronous command-and-control (C2) server with a REST API and a web interface.

2. **Plugins**. These are separate repositories that hang off of the core framework, providing additional functionality. Examples include agents, GUI interfaces, Collections of TTPs and more. 

## Common Uses of Caldera



# Installing MITRE Caldera
Caldera can be installed using the concise installation commands or installed using a docker container. There are some baseline requirements for the system that it is being installed on. 

## Requirements

- Linux or MacOS operating system
- Python 3.8 or later
- NodeJS v16 or later
- curl
- A modern browser
- The packages listed in the [requirements file](https://github.com/mitre/caldera/blob/master/requirements.txt)

### Recommended Specs

- GoLang 1.17+ (for optimal agent functionality)
- Hardware: 8GB+ RAM and 2+ CPUs
- The packages listed in the [dev requirements file](https://github.com/mitre/caldera/blob/master/requirements-dev.txt)

## Installation

### Concise
For the concise installation caldera can be installed by executing the following 4 commands in a terminal
```
git clone https://github.com/mitre/caldera.git --recursive
cd caldera
pip3 install -r requirements.txt
python3 server.py --insecure --build
```
To install specific versions one needs to execute 










### Links
https://caldera.readthedocs.io/en/latest/

https://caldera.readthedocs.io/en/latest/Installing-Caldera.html

https://caldera.readthedocs.io/en/latest/Getting-started.html

