FROM ubuntu:latest

# build dependencies
RUN apt-get -y update \
    && apt-get -y install iproute2 iputils-ping nano wget bzip2 make gcc libssl-dev \
    && apt-get install -y libnuma-dev libpcap-dev meson python3-pyelftools
# sudo pip install pyelftools
# pip install --upgrade meson

# build dpdk
RUN git clone --depth 1 git@github.com:DPDK/dpdk.git \
    && cd dpdk && meson build && ninja -C build

# build strongswan
RUN git clone --depth 1 git@github.com:strongswan/strongswan.git \
    && cd strongswan \
    && ./configure --prefix=/usr --sysconfdir=/etc --disable-defaults      \
        --enable-charon --enable-ikev2 --enable-nonce --enable-random     \
        --enable-openssl --enable-pem --enable-x509 --enable-pubkey       \
        --enable-constraints --enable-pki --enable-socket-default         \
        --enable-kernel-netlink --enable-swanctl --enable-resolve         \
        --enable-eap-identity --enable-eap-md5 --enable-eap-dynamic       \
        --enable-eap-tls --enable-updown --enable-vici --enable-ml        \
        --enable-silent-rules  \
    &&  make all && make install

# build strongswan with dpdk support

# build package
