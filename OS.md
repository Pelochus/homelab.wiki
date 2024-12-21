I'm currently using Ubuntu Server 24.04 LTS. I'm using Ubuntu due to widespread support and simplicity. 

# Configuration
- Install on internal SSD
- Enable SSH
- Add non-root main user. Add to docker & sudoers groups
- 16 GB SWAP
- Configure cron, for automating backups/updates/maintenance...
- Open VPN Wireguard port (51820/UDP)
- Open NGINX port (80/TCP)
- Open Minecraft ports (25565/both & 19132/UDP)
- (Optional) If using an external storage, add entry to /etc/fstab. Mount in /media/hdd or /media/ssd or whatever type of storage is.

Only VPN port is open because WireGuard has a really low network overhead, so it is easier and more secure to just open the VPN port to connect to every other service (SSH, Pi-Hole, NAS...). Minecraft is an exception here, shouldn't give VPN profiles to every friend/family member that wants to connect to the server

## Adding aliases to .bashrc
To add my aliases list to ```.bashrc``` just insert this command:

```shell
# NOTE: I have an Ansible playbook that should do this automatically
cat aliases-list.txt >> /home/$USER/.bashrc
cat aliases-list.txt >> /root/.bashrc
```
This assumes ```aliases-list.txt``` is in the root of the current path. Substitute ```user``` with the corresponding username used. It is a personal list, so it may be useless for anyone else

If after a reboot or changing SSH session aliases don't work, see this [guide](https://stackoverflow.com/questions/51876792/why-must-i-source-bashrc-every-time-i-open-terminal-for-aliases-to-work). In short:

```shell
echo "source /root/.bashrc" >> /root/.bash_profile
```

# Maintenance
Since any mini PC is simple enough to not need any hardware maintenance (apart from replacing broken parts), I added this section here in OS, which is the only section that needs frequent maintenance. There is a specific [script](https://github.com/Pelochus/pelochus-homelab/os/os-maintenance.sh) for maintenance which does the following:
- **Update && clean:** Runs apt looking to update software and calls apt autoclean afterwards
- **Pi-Hole Update:** Runs pihole -up in order to update Pi-Hole adlists
- **Remove APT cache && unnecessary dependencies:** Runs apt clean, which removes all cache for apt and autoremove for unnecessary dependencies
- **Reboot:** This option is there only for chaining with the previous options when doing an automatic maintenance
- **TODO:** Defrag? (could be dangerous without backup power), Full cache clean? Remove logs older than 1 month?

This maintenance script uses **apt full-upgrade** (same as apt-get dist-upgrade) instead of upgrade. See main difference [here](https://askubuntu.com/questions/194651/why-use-apt-get-upgrade-instead-of-apt-get-dist-upgrade)

# Alternatives
Here are some OS alternatives:
- **CasaOS:** New contender, quite interesting, even has an "appstore" for typical Docker containers in homelabs
- **DietPi:** Even more lightweight than Armbian, also has many utilities pre-installed for ease of setup. Suited for Pis

# TODO:
- Change Filesystem to ZFS/BTRFS?
- Investigate MergerFS and SnapRAID (future builds with proper server HW and storage)