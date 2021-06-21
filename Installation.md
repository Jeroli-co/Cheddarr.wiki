:warning: Cheddarr is in ALPHA stage, keep in mind that some things are very likely to break.

> After installing Cheddarr, head over to http://[addresss]:9090

# Docker
> You can use the image jerolico/cheddarr:develop to have pre-releases

## Basic
```
docker run -d \
  --name cheddarr \
  -e TZ=Europe/Paris \
  -p 9090:9090 \
  -v /path/to/config/folder:/app/config \
  --restart unless-stopped \
  jerolico/cheddarr
```

## Compose
```
version: '3'

services:
  cheddarr:
    image: jerolico/cheddarr:latest
    container_name: cheddarr
    environment:
      - TZ=Europe/Paris
    ports:
      - 9090:9090
    volumes:
      - /path/to/config/folder:/app/config
    restart: unless-stopped
```

## Update
```
# Stop the Cheddarr container
docker stop cheddarr

# Remove the Cheddarr container
docker rm cheddarr

# Pull the latest update
docker pull jerolico/cheddarr

# Run the updated Cheddarr container as in the Basic section
docker run ... 
```