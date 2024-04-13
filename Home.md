Welcome to the Wiki. This Wiki's purpose is to have a brief explanation of the following sections:
- General: Including hardware, OS, software and backups
- Technical: For each technology used, mainly Ansible and Docker

# Index
- General:
  - [Hardware](https://github.com/Pelochus/pelochus-homelab/wiki/Hardware)
  - [OS](https://github.com/Pelochus/pelochus-homelab/wiki/OS)
  - [Software](https://github.com/Pelochus/pelochus-homelab/wiki/Software)
  - [Backups](https://github.com/Pelochus/pelochus-homelab/wiki/Backups)
- Technical:
  - [Ansible](https://github.com/Pelochus/pelochus-homelab/wiki/Ansible)
  - [Docker](https://github.com/Pelochus/pelochus-homelab/wiki/Docker)

# General Info
## Hardware
This is the hardware used:
- Intel Mini PC (N100 Alder Lake, 16 GB RAM, 512 GB SATA SSD)
- WD external HDD 4TB
- Gigabit Ethernet

## OS
I am using Ubuntu Server 24.04 LTS as the main OS. Plain and simple, long support. In the future, I may migrate to Debian, but currently Debian 12 does not have the kernel version I want.

## Software
Here's a list of the main services/programs used. It is **approximately ordered by importance / ease of installation and, due to ease of installation, preferred order of installation**:
- Pi-Hole
- Wireguard Easy
- Netdata
- NGINX Proxy Manager
- VSCode Server
- qBittorrent with webUI enabled
- Kernel Samba + SFTP (Simple NAS setup)
- Jellyfin + *Arr Software + Jellyseer
- Minecraft Server with Geyser
- Homarr

## Backups
Right now, the backup strategy is only limited to software config files. For example, adlists and configuration of Pi-Hole or PiVPN profiles.

## Guides
Guides I used for building this server:

[Full Homeserver Guide](https://github.com/zilexa/Homeserver)

[Armbian Fine Tuning](https://docs.armbian.com/User-Guide_Fine-Tuning/)

[qBittorrent with webUI + daemon](https://github.com/qbittorrent/qBittorrent/wiki/Running-qBittorrent-without-X-server-(WebUI-only,-systemd-service-set-up,-Ubuntu-15.04-or-newer))

[Jellyfin Ubuntu Installation](https://jellyfin.org/docs/general/installation/linux/#ubuntu-repository)

[WikiArr for *Arr Installations](https://wiki.servarr.com/)

[Minecraft Server in Docker with Bedrock support](https://jamesachambers.com/minecraft-java-bedrock-server-together-geyser-floodgate/)

[Use SSL in Local Network](https://www.youtube.com/watch?v=qlcVx-k-02E)

[DuckDNS Configuration](https://www.duckdns.org/install.jsp?tab=linux-cron)
