# Install Pre-requisites

`sudo apt install build-essential`

`sudo apt update`

`sudo apt install -y pkg-config dh-autoreconf ncurses-dev build-essential libssl-dev libpcap-dev libncurses5-dev libsctp-dev lksctp-tools cmake`


## Download sipp source code and extract to folder

`cd /usr/local/src/`

`wget -c https://github.com/SIPp/sipp/releases/download/v3.7.3/sipp-3.7.3.tar.gz`

`tar -xvf sipp-3.7.3.tar.gz`

`cd sipp-3.7.3/`

### Compile and make with TLS, PCAP Play and SCTP support
There are four options to compile SIPp
1. Without TLS (Transport Layer Security), SCTP or PCAP support – this is the recommended setup if you don’t need to handle SCTP, TLS or PCAP:
2.	With TLS support, you must have installed [OpenSSL library](https://www.openssl.org/) (>=0.9.8) (which may come with your system) or [WolfSSL library](https://www.wolfssl.com/) (>=3.15.0). Building SIPp consists only of adding the -DUSE_SSL=1 option to the cmake command:
3.	With PCAP play support:
4.	With SCTP support:

To combine all the options

`cmake . -DUSE_SSL=1 -DUSE_PCAP=1 -DUSE_SCTP=1`

`make`
