Calls arrive at FusionPBX running at: 10.7.100.157

UI at: https://10.7.100.157
Username: admin
Password: 4VAvJAyTkz09P

Then they are routed to an Asterisk that is running at: 10.7.100.76

Start asterisk: sudo asterisk -cvvv

Can see logs of the Python code at: tail -f /tmp/chatagi.*

The code is at: /home/metasix/asterisk-asr