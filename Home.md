Welcome to the metasix-asterisk-asr wiki!

# Install

The instructions below were used to set up the project in an Ubuntu 16.04 Linux.

```
cd ~
sudo apt update
sudo apt install asterisk git
git clone https://github.com/pedosb/metasix-asterisk-asr
sudo rm -rf /etc/asterisk/
sudo ln -s ~/metasix-asterisk-asr/asterisk/ /etc/
sudo mkdir -p /home/metasix/asterisk-asr/
```