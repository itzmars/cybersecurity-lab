FROM kalilinux/kali-rolling

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    nmap \
    tcpdump \
    iproute2 \
    iputils-ping \
    dnsutils \
    curl \
    netcat-openbsd \
    traceroute \
    dir\
    gobuster \
    whois \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

CMD ["sleep", "infinity"]