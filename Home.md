Welcome to the metasix-asterisk-asr wiki!

# Install

You need an Asterisk, to install on Ubuntu 16.04 I used the instructions from [1]. The steps are replicated below.

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install build-essential
sudo apt-get install git-core subversion libjansson-dev sqlite autoconf automake libxml2-dev libncurses5-dev libtool curl
cd /usr/src/
sudo curl -LO http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-15-current.tar.gz
sudo tar -zxvf asterisk-15-current.tar.gz
cd /usr/src/asterisk-15.5.0
sudo ./contrib/scripts/install_prereq install
sudo ./configure 
sudo make
sudo make install
sudo make samples
cd ~
sudo apt update
git clone https://github.com/pedosb/metasix-asterisk-asr
sudo rm -rf /etc/asterisk/
sudo ln -s ~/metasix-asterisk-asr/asterisk/ /etc/
sudo mkdir -p /home/metasix/
sudo ln -s ~/metasix-asterisk-asr/ /home/metasix/asterisk-asr
sudo apt install python-pip sox
pip install pyst2 requests sox
```

Now configure your SIP client, use the User: 9001, Password: 9001, and IP of your server. One example below is the configuration of CSIPSimple on Android. To test the system call the number 2. To configure more other accounts follow the default Asterisk configurations in `/etc/asterisk/sip.conf`, and to change the channel `/etc/asterisk/extensions.conf`.

![](https://github.com/pedosb/metasix-asterisk-asr/raw/master/Screenshot_20180722-120128_CSipSimple.jpg)

[1] https://linuxhostsupport.com/blog/how-to-install-asterisk-on-ubuntu-16-04/