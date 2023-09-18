CPU: 1vCPU

Arch: ARM64/v8

Ram: 6 GB

Host: Oracle Cloud

Location: Frankfurt, Deutschland

OS: Ubuntu 22.04

## Tailscale setup

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
```

## Auto updates

### Ubuntu Linux

Ubuntu auto updates have been set up to apply upgrades at 20 CEST

https://wiki.debian.org/UnattendedUpgrades

steps to setup upgrades at 18:00 Local(UTC) Server time, so 20:00 CEST:

- sudo systemctl edit apt-daily-upgrade.timer

add this between the comment lines

```
[Timer]

OnCalendar=

OnCalendar=18:00

RandomizedDelaySec=0
```

- sudo systemctl restart apt-daily-upgrade.timer

- sudo systemctl status apt-daily-upgrade.timer

check when the services are going to be activated

then follow this guide:

<https://linuxiac.com/how-to-set-up-automatic-updates-on-debian/>

**add `"Docker:${distro_codename}"` and `"Tailscale:${distro_codename}"` to allowed origins to update docker and Tailscale**

## Enable IPv6

https://blog.51sec.org/2021/09/enable-ipv6-on-oracle-cloud.html

## Enable IPv6 in the docker bridge network
https://docs.docker.com/config/daemon/ipv6/#use-ipv6-for-the-default-bridge-network/

/etc/docker/daemon.json
```json
{
  "ipv6": true,
  "fixed-cidr-v6": "fd00::/80",
  "experimental": true,
  "ip6tables": true,
  "userns-remap": "ubuntu"
}
```