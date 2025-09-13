FROM ubuntu:22.04
RUN apt-get update && apt-get install -y \
    openssh-server \
    sudo \
    && rm -rf /var/lib/apt/lists/*
RUN useradd -ms /bin/bash uwu && echo "uwu:iloveuet" | chpasswd && adduser uwu sudo
RUN mkdir /var/run/sshd
EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
