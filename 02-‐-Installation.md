## Installing Docker

Please follow the instructions from the official Docker documents:

https://docs.docker.com/engine/install/

So far I've been running everything on Debian 12 and 13, both works without any known issues.

## Downloading 

``git clone https://github.com/rootifera/GameCubby.git``

## .env File Configuration

This is a fairly simple and straight forward file. 

First you will need to take a copy of the env.default file 

``cp env.default .env``

the content of the file. If you don't change anything this should work as it is but I highly recommend at least changing the passwords. 

```
# ======================================
# Database                             #
# ======================================
DB_HOST=gamecubby-db
DB_PORT=5432
DB_NAME=gamecubby
DB_USER=gamecubby
DB_PASSWORD=gamecubby

# ======================================
# Database Maintenance Role            #
# ======================================
# Used for backup and restore
# Please use a better password but
# ideally no special characters.
MAINT_DB_USER=gc_maint
MAINT_DB_PASSWORD=change-me-strong

# ======================================
# Maintenance/Backups paths            #
# ======================================
# These paths exist inside the containers
# and are bind-mounted from the host
# Don't change unless you know what you are doing
GC_MAINT_FILE=/storage/maintenance.json
GC_BACKUPS_DIR=/storage/backups

# ======================================
# Auto-backup scheduling and Cleanup   #
# ======================================
# This is in UTC
AUTOBACKUPS=yes
CLEAR_MANUAL_BACKUPS=no
BACKUP_RETENTION_DAYS=14
BACKUP_TIME=03:00

# ======================================
# Reverse Proxy (NGINX, HAProxy etc)   #
# ======================================
# PROXY=true: Always secure cookes, use this if you are behind a proxy with SSL.
# If you set that true and access IP:PORT over HTTP your login will not work.
# PROXY=false: Only secure over HTTPS. Use this if you are accessing GC by IP:PORT
PROXY=false

# ======================================
# Web Port                             #
# ======================================
# Change this to access your WebUI via different port.
WEB_PORT=3000
```
