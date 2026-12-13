# Proxy configuration

We are going to set up Privoxy to serve the Socks5 Tor proxy as a HTTP proxy.

```bash
sudo nano /etc/privoxy/config
```
- Now add in anywhere in the file this line (Search for it's section then add it for clarity):
```conf
forward-socks5t / 127.0.0.1:9050 .
```
- Save via Ctrl+S then close via Ctrl+X.

Start it's service:
```bash
sudo systemctl enable privoxy && sudo systemctl restart privoxy
```
Done. You don't have to look back at this again.
