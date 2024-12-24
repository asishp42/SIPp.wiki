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
`cmake . -DUSE_SSL=1 -DUSE_PCAP=1 -DUSE_SCTP=1`

`make`
