1. Install `$ curl -L git.io/getbrook | bash`
1. Reload daemon `$ sudo systemctl daemon-reload`
1. Configure command options `sudo vim /etc/default/brook`
1. Start `$ sudo systemctl start brook.service`
1. Stop `$ sudo systemctl stop brook.service`
1. Start on bootup `$ sudo systemctl enable brook.service`