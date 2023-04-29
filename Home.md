Welcome to the docker-file wiki!
# Ubuntu 20.04

FROM ubuntu:20.04
MAINTAINER SCM "scm@jlq.com"


# Setup basic enviroment
COPY host/trusted.gpg /etc/apt/
RUN \
rm /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal main restricted" > /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal-updates main restricted" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal universe" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal-updates universe" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal multiverse" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal-updates multiverse" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal-backports main restricted universe multiverse" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal-security main restricted" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal-security universe" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/apt-ubuntu/ focal-security multiverse" >> /etc/apt/sources.list && \
echo "deb http://shnrm.jlq.com:8081/repository/ros-proxy/ focal  main" >> /etc/apt/sources.list && \
apt-get update && \
apt-get install -y curl wget sudo net-tools iputils-ping vim curl sed zip unzip gzip bzip2 tar cpio rsync file wget openssh-server && \
apt-get autoclean -y && \
apt-get autoremove -y && \
rm -rf /var/lib/apt/lists/*


# Prepare build&development tools
RUN \
apt-get update && \
apt-get install -y git ccache make binutils build-essential gcc g++ patch perl bc flex bison uuid-dev python-is-python3 python3-pycryptodome openssl libssl-dev libc6-i386 lib32stdc++6 && \
apt-get autoclean -y && \
apt-get autoremove -y && \
rm -rf /var/lib/apt/lists/*


# Add scm user
RUN \
useradd -c 'scm user' -m -d /home/scm -s /bin/bash scm && \
sed -i -e '/\%sudo/ c \%sudo ALL=(ALL) NOPASSWD: ALL' /etc/sudoers &&\
usermod -a -G sudo scm
WORKDIR /home/scm
USER scm

# Generate ssh key and configurate git
ARG SSH_KEY
RUN \
ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa && \
cat ~/.ssh/id_rsa.pub && \
echo "$SSH_KEY" > ./.ssh/id_rsa_11 && \
chmod 600 ./.ssh/id_rsa_11 && \
echo HOST * > ./.ssh/config && \
echo "  StrictHostKeyChecking no" >> ./.ssh/config && \
echo "  UserKnownHostsFile=/dev/null" >> ./.ssh/config && \
echo "Host devportal.jlq.com" >> ./.ssh/config && \
echo "  IdentityFile ~/.ssh/id_rsa_11" >> ./.ssh/config && \
git config --global user.email "scm@jlq.com" && \
git config --global user.name "scm"

#setup pyenv enviroment
ADD [--chown=scm:scm]  pyenv ./
RUN \
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc && \
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc && \
echo 'eval "$(pyenv init -)"' >> ~/.bashrc

USER root
RUN \
apt-get update && \
apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev && \
chown -R  scm:scm /home/scm/.pyenv

CMD ["pyenv install 2.7.17"]

ENTRYPOINT /bin/bash