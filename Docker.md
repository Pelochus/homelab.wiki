# Before running
Check in each compose file if paths are correct, especially for those services who need an external path, like qBittorrent for downloading torrents

## Structure
Right now, the structure is pretty simple, just 4 folders for each stack. All data is stored there, unless stored on an external, common path:

```bash
├── media
│   ├── jellyfin
│   │   ├── config
│   │   ├── data
│   ├── qbittorrent
│   │   ├── config
│   ├── docker-compose.yml
├── monitoring
│   ├── homarr
│   │   ├── config
│   │   ├── icons
│   ├── docker-compose.yml
```

_This example is a reduced version of the real one_

# Deploying
Ansible should do this entirely automatically, however, some useful commands:

```bash
docker-compose up -d # Run each stack if inside folder (pulls images if necessary)
docker-compose down  # Stop an entire stack AND erases containers (preferable to stop)
docker-compose pull  # Update images
docker-compose ps    # See compose running (instead of each container)
```

# Autoupdating
TODO: Might be done with Ansible or with something like Watchtower

# More info
Search for each image's docs, these images are not modified, only configured from the official sources

# TODO:
- Add IP per container (10.0.1.2 for Grafana, for example)