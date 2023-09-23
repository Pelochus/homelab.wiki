# pelochus-homelab Wiki
Welcome to the Wiki. This Wiki's purpose is to have a brief explanation of the following sections:
- General: Including hardware, OS, software and backups
- Technical: For each technology used, mainly Ansible and Docker

# Index
- General:
  - [Hardware]()
  - [OS]()
  - [Software]()
  - [Backups]()
- Technical:
  - [Ansible]()
  - [Docker]()

# General Info
## Hardware
This is the hardware used:
- Orange Pi 5 4GB
- Heatsinks + Fan + Case
- 5V4A USB-C PSU
- WD external HDD 4TB
- Gigabit Ethernet

## OS
I am using Armbian as the main OS. It is lighter than the official Orange Pi OS, has more support and probably will be updated way more and longer in time. There are more details in this wiki, about configuration, maintenance, automation...

## Software
Here's a list of the main services/programs used. It is **approximately ordered by importance / ease of installation and, due to ease of installation, preferred order of installation**:
- Pi-Hole
- PiVPN with Wireguard
- Netdata
- qBittorrent with webUI enabled
- Samba + SFTP (Simple NAS setup)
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
