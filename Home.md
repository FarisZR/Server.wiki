CPU: 6vCPU

Arch: aarch64

Ram: 8 GB

Location: Deutschland

OS: RHEL 9

## Tailscale setup

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
```

## Auto updates

## Enable IPv6 in docker
https://docs.docker.com/config/daemon/ipv6/#use-ipv6-for-the-default-bridge-network/

/etc/docker/daemon.json
```json
{
  "ipv6": true,
  "fixed-cidr-v6": "fd00::/80",
  "experimental": true,
  "ip6tables": true,
  "userns-remap": "ubuntu",
  "default-address-pools": [
    { "base": "172.17.0.0/16", "size": 16 },
    { "base": "172.18.0.0/16", "size": 16 },
    { "base": "172.19.0.0/16", "size": 16 },
    { "base": "172.20.0.0/14", "size": 16 },
    { "base": "172.24.0.0/14", "size": 16 },
    { "base": "172.28.0.0/14", "size": 16 },
    { "base": "192.168.0.0/16", "size": 20 },
    { "base": "fda9:3e09::/104", "size": 112 }
  ]
}
```