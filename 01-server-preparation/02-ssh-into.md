# SSH into the server

- If the server is on your local network log into your router or DHCP server and assign it a static IP.

This one should be easy:

```bash
ssh <username>@<server-ip>
```

Enter your password and you will have shell access.

We need sudo access now. Do:

```bash
su
```

Enter the root user password and get shell as the root

Then:
```
sudo usermod -aG sudo <username>
```

Exit out of both shells:
```bash
exit
```
```bash
exit
```

Then reconnect to the normal user's shell:
```bash
ssh <username>@<server-ip>
```

Great. From now on all you need to do to gain shell access again is:
```bash
ssh <username>@<server-ip>
```
