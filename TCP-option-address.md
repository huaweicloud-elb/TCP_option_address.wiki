# TCP option address

TCP option address (TOA) is kernel module which obtains the source IPv4 address from the option section of TCP header.

## How to use TOA module?

The TOA kernel module is used on backend servers to obtain the real IP address of a client.

### Requirement

The development environment for compiling the kernel module.

### Installation

Download the source.

Enter the source code directory and compile the module:
```
cd src
make
```

Load the kernel module:
```
sudo insmod toa.ko
```

## Distributed license

TOA is distributed under the terms of the GNU General Public License v2.0. The full terms and conditions of this license are detailed in the LICENSE file.