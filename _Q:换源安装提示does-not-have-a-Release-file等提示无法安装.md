A: 通过以下方式还原更新源重新安装
```
mv /etc/apt/source.list.bak /etc/apt/source.list
export LC_ALL=en_US.UTF-8
apt update && apt -y install git && git clone https://github.com/ivanhao/pvetools.git \
&& cd pvetools && ln -s `pwd`/pvetools.sh /usr/bin/pvetools && pvetools
```
 
