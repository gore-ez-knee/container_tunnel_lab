FROM ubuntu:latest

RUN apt update && apt install iproute2 openssh-server sudo -y

RUN mkdir /var/run/sshd

RUN useradd -m -s /bin/bash -g root -G sudo -u 1001 johnny 

RUN  echo 'johnny:L33tHax0r' | chpasswd

RUN echo 'root:toor' | chpasswd

EXPOSE 22

RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

RUN sed 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' -i /etc/pam.d/sshd

CMD ["/usr/sbin/sshd","-D"]
