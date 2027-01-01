---
author: Kelvin Wangonya
date: '2026-12-31T21:30:00+03:00'
title: 'How I set up my home server'
draft: false
tags:
  - linux
  - homelab
---

Setting up a home server is something I've wanted to do for a long time. I finally got around to doing it over my Christmas break this year.

{{< figure src="m920s.webp" alt="A Lenovo ThinkCentre M920s on a shelf, with CDs stacked on top" caption="The server, doubling as a CD shelf." >}}

It's a Lenovo ThinkCentre M920s with an i5-9500, 8 GB of RAM, a 256 GB NVMe drive for the system and a 500 GB hard drive for media. It does two things for now: it streams my music and shows, and it blocks ads on my laptop and phone, including when I'm not at home.

This is mostly documentation for future me, but it might be useful if you're setting up something similar.

```
  +-------------------------------------+     +------------+
  |            Mac and phone            |     | Cloudflare |
  |           at home or away           |     |    DNS     |
  +------------+--------------------+---+     +------------+
               | home network       | DNS over      ^ allowed
               | or Tailscale       | Tailscale     | lookups
               |                    |               |
+- m920s ------+--------------------+---------------+--------+
|              |                    |               |        |
| +- Docker ---+--------------------+---------------+------+ |
| |            v                    v               |      | |
| | +----------------------+    +-------------------+----+ | |
| | |       Jellyfin       |    |      AdGuard Home      | | |
| | | movies, music, shows |    |    DNS ad blocking     | | |
| | +----------------------+    +------------------------+ | |
| |            ^                                           | |
| +------------+-------------------------------------------+ |
|              | read-only                                   |
|              |                                             |
|   +----------+-----------+    +------------------------+   |
|   |  500 GB hard drive   |    |   256 GB NVMe drive    |   |
|   |        media         |    | system, apps, configs  |   |
|   +----------------------+    +-----------+------------+   |
|                                           |                |
+-------------------------------------------+----------------+
                                            |
                                            | configs only
                                            v
                                +------------------------+
                                |  private GitHub repo   |
                                +------------------------+
```

## The pieces

- **Ubuntu Server** on the NVMe drive. The hard drive is mounted separately at `/srv/media`.
- **Docker Compose** runs the apps. Each one gets a folder with its own `compose.yaml`.
- **[Jellyfin](https://jellyfin.org/)** streams the media. It can read the media drive but can't write to it.
- **[AdGuard Home](https://adguard.com/en/adguard-home/overview.html)** answers DNS lookups for my laptop and phone. Ad and tracker domains get `0.0.0.0` back, so they never load. Everything else is passed on to Cloudflare.
- **[Tailscale](https://tailscale.com/)** puts the server, my laptop and my phone on one private network, wherever they are. I didn't have to open any ports on my router.

## AdGuard Home

The only unusual thing in this compose file is the ports, which are tied to the server's Tailscale address:

```yaml
services:
  adguard:
    image: adguard/adguardhome:v1.0.3
    container_name: adguard
    ports:
      - "${TAILSCALE_IP:?set it in .env}:53:53/tcp"
      - "${TAILSCALE_IP}:53:53/udp"
      - "${TAILSCALE_IP}:3000:3000/tcp"
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
    healthcheck:
      test: ["CMD", "nslookup", "-type=a", "healthcheck.adguardhome.test.", "127.0.0.1"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
    restart: unless-stopped
```

That's because Ubuntu already has something listening on port 53 (`systemd-resolved`, on `127.0.0.53`), so publishing on every address would clash with it.

In Tailscale's DNS settings, I added the same address as the global nameserver and turned on the option to override local DNS. Devices use AdGuard while they're connected to Tailscale, and go back to their normal DNS when they disconnect.

To check that it works:

```shell
$ nslookup doubleclick.net
...
Name:	doubleclick.net
Address: 0.0.0.0
```

In a browser, [uBlock Origin](https://ublockorigin.com/) does a better job of blocking ads, because it can see the page itself and AdGuard only sees domain names. What AdGuard adds is everything outside the browser, mainly ads and trackers in phone apps. The two work fine together.

The tradeoff is that when the server is down, so is DNS on every device connected to Tailscale, until I disconnect it.

## A login message worth reading

Ubuntu's default SSH login message is mostly links and an ad. I replaced it with a script in `/etc/update-motd.d/` that shows what I actually want to know:

```
m920s · Ubuntu 26.04.1 · up 19 hours, 24 minutes

  load 0.02    temp 31°C    mem 1.1G / 7.1G

  Disks
    /              11G / 233G    5%   210G free
    /srv/media    174G / 458G   38%   285G free

  Media
    shows      41G   1 show, 62 episodes
    music     133G   86 artists, 333 albums
    movies   empty

  Recently added
    31 Dec  Trabolee & Akili Blaq/SADFA (2020)
    31 Dec  Trabolee & Akili Blaq/Malizaroho (1NE) (2022)
    31 Dec  Kaa La Moto/KESI (2019)

  Services
    adguard    Up 19 hours (healthy)
    jellyfin   Up 19 hours (healthy)

  Attention
    ! 7 updates available
      → sudo apt update && sudo apt full-upgrade
```

The last section only shows up when something needs doing: a disk filling up, a container that has stopped, a failing drive, a pending reboot. Each warning comes with the command to run next.

There's only one show and no movies for now, because the drive is too small for everything I want on it. I'll add more when I move everything to a bigger hard drive.

## Things that tripped me up

**AdGuard's admin page changes port after setup.** The setup wizard runs on port 3000, but it suggests port 80 for the admin page. If you only published 3000, change it back to 3000 in the wizard, or the page stops loading once you finish.

**Docker can start before Tailscale.** The Tailscale address might not exist yet at boot, and Docker can't publish a port on an address that isn't there. This setting allows it:

```shell
echo 'net.ipv4.ip_nonlocal_bind = 1' | sudo tee /etc/sysctl.d/90-adguard-tailscale.conf
sudo sysctl -p /etc/sysctl.d/90-adguard-tailscale.conf
```

**The server shouldn't use its own DNS.** I ran `tailscale up --accept-dns=false` on it. Otherwise it would depend on a container it has to start itself.

**Tailscale keys expire.** Mine was set to run out after about six months, which would have taken DNS down with it. You can disable expiry per device in the admin console.

**`grep -q` and `pipefail` don't always get along.** My script for turning off SSH password logins checked the result like this:

```shell
set -o pipefail
sshd -T | grep -qx 'passwordauthentication no'
```

It kept reporting failure even though the setting was right. `grep -q` exits as soon as it finds a match, `sshd` gets killed for writing to a closed pipe, and `pipefail` turns that into an error. Saving the output to a variable first fixes it.

## Rebuilding it

All the compose files and scripts are in a private Git repo, along with a guide for rebuilding the server from an empty machine. The `.gitignore` ignores everything by default and lists what to keep, so I can't commit an app's data or a password by accident:

```
/*
!/.gitignore
!/*.md
!/*/
/*/*
!/*/compose.yaml
!/*/env.example
!/*/*.sh
```

What the repo doesn't have is data, like Jellyfin's watch history or the media itself, which is on a single hard drive. Backups are next.
