## Systemd netns support
You can use `PrivateNetwork=yes` to create a netns automatically when starting a systemd unit; but that netns is unnamed, which means it is hard to access it by user. 

A systemd unit cannot use a named netns (created by `ip netns add` command) directly.

This project implements a way to let a systemd unit use a named netns.

## Put a systemd service to a named netns

Assume you want to put `bar.service` into netns `foo`, Create a file named `/etc/systemd/system/bar.service.d/netns.conf` and put the following content in:
```
[Unit]
BindsTo=netns@foo.service
After=netns@foo.service
JoinsNamespaceOf=netns@foo.service

[Service]
PrivateNetwork=yes
```
Do a `systemctl daemon-reload` afterwards. If you have enabled it, `systemctl reenable bar.service` too.

If you need automatic bridging or NAT, `systemctl enable netns-bridge@foo.service` or `systemctl enable netns-nat@foo.service`.