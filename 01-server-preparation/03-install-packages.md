# Install Packages

Get your Debian release name:
```bash
lsb_release -cs
```
- Keep the output in mind.

List files in `/etc/apt`:
```bash 
ls /etc/apt
```

1. If `/etc/apt/sources.list` exists:
	-  Read it's content.
		 ```bash
		 cat /etc/apt/sources.list 
		 ```
		If it contains mirror URLs open it:
		```bash
		sudo nano /etc/apt/sources.list 
		 ```
		 Clear everything with Ctrl+K. Paste the content below instead via Ctrl+Shift+V:
		 ```conf
		deb http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware
		deb-src http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware

		deb http://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware
		deb-src http://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware

		deb http://deb.debian.org/debian/ trixie-updates main contrib non-free non-free-firmware
		deb-src http://deb.debian.org/debian/ trixie-updates main contrib non-free non-free-firmware

		deb http://deb.debian.org/debian/ trixie-backports main
		deb-src http://deb.debian.org/debian/ trixie-backports main
		```
		- replace `trixie` with whatever `lsb_release -cs` has returned.
		- Save via Ctrl+S then close via Ctrl+X.

2. If none of that was the case, your source file may be `/etc/apt/sources.list.d/debian.sources`.  Repeat the step above for this file instead of `/etc/apt/sources.list`.




Update your package manager:
```bash 
sudo apt update
```

Upgrade your server (May take a while):
```bash 
sudo apt upgrade
```

Install packages:
```bash 
sudo apt install tor privoxy proxychains4 net-tools nmap ca-certificates curl git xrdp iptables iptables-persistent
```

Configure Tor:
```bash
nano /etc/tor/torrc
```
- Search for `DataDirectory` with Ctrl+F. You must uncomment the line and make sure it is configured to:
```bash
DataDirectory /var/lib/tor
```
- Save via Ctrl+S then close via Ctrl+X.

Disable the tor's default service fully:
```bash
sudo systemctl stop tor && sudo systemctl disable tor
```
Create a new service:
```bash
sudo nano /etc/systemd/system/custom-tor.service
```
- Write the following content:
```service
[Unit]
Description=Custom TOR Service 
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=debian-tor
Group=debian-tor

WorkingDirectory=/var/lib/tor
ExecStart=/bin/tor

Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```
- Save via Ctrl+S then close via Ctrl+X.

Fix the permissions on the working directory:
```bash
sudo chown -R debian-tor:debian-tor /var/lib/tor
```
Now install the systemd service we just created:
```bash
sudo systemctl daemon-reload && sudo systemctl enable custom-tor.service && sudo systemctl start custom-tor.service
```

Okay now we should get `proxychains4` up and running with tor:
```bash
sudo nano /etc/proxychains4.conf
```
- Uncomment the line where it holds the socks address and edit it to:
```conf
socks5 	127.0.0.1 9050
```
- Save via Ctrl+S then close via Ctrl+X.

Now we are solid. Wait a little until our Tor service bootstraps then test updating your package manager via Tor:
```bash
sudo proxychains4 apt update
```
From now on use these commands in order to update and upgrade your server's software in general:
```bash
sudo proxychains4 apt update
```
```bash
sudo proxychains4 apt upgrade
```
Nice job.



