# Pre-installation

Make sure you have the following on hand:

* Ubuntu 18.04 server
* private key for your node
* node identifier (eg. '001F')
* link to genesis URL

# Installation

Execute the following commands:

``` bash
sudo add-apt-repository ppa:adshares/releases
sudo apt-get update
sudo apt-get install ads
```
That's it! ADS is now installed on your machine. To join the network you still need to configure and start it.


# Configuration

```bash
sudo ads-service configure
```

The interactive `ads-service configure` will walk you through the configuration. Some of the steps can be skipped by accepting the default option. For the configuration process to be successful, you'll need to provide:

* private key
* node identifier
* node interface (ip)

# Joining the network

To finish the installation and join the ADS network, start the node:

```bash
sudo ads-service start
sudo ads-service status
```
## Usage
```
usage: ads-service [-h] [-w WORKING_DIR] [-g GENESIS_URL] [-f]
                   {start,stop,restart,configure,status}

Maintenance service for the ADS network.

positional arguments:
  {start,stop,restart,configure,status}

optional arguments:
  -h, --help            show this help message and exit
  -w WORKING_DIR, --working-dir WORKING_DIR
                        working directory (default "~/.adsd")
  -g GENESIS_URL, --genesis-url GENESIS_URL
                        URL to genesis file (default official genesis)
  -f, --force
```