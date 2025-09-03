## Installing Docker

Follow the instructions from the official Docker documentation:\
<https://docs.docker.com/engine/install/>

So far, I've been running everything on Debian 12 and 13. Both work
without any known issues.



## Downloading

``` bash
git clone https://github.com/rootifera/GameCubby.git
```


## .env File Configuration

This file is fairly simple and straightforward.

First, take a copy of the `env.default` file:

``` bash
cp env.default .env
```

If you don't change anything, it should work as-is, but I highly
recommend changing at least the passwords.

    # ======================================
    # Database
    # ======================================
    DB_HOST=gamecubby-db
    DB_PORT=5432
    DB_NAME=gamecubby
    DB_USER=gamecubby
    DB_PASSWORD=gamecubby

    # ======================================
    # Database Maintenance Role
    # ======================================
    # Used for backup and restore
    # Please use a better password but
    # ideally no special characters.
    MAINT_DB_USER=gc_maint
    MAINT_DB_PASSWORD=change-me-strong

    # ======================================
    # Maintenance/Backups paths
    # ======================================
    # These paths exist inside the containers
    # and are bind-mounted from the host
    # Don’t change unless you know what you are doing
    GC_MAINT_FILE=/storage/maintenance.json
    GC_BACKUPS_DIR=/storage/backups

    # ======================================
    # Auto-backup scheduling and Cleanup
    # ======================================
    # This is in UTC
    AUTOBACKUPS=yes
    CLEAR_MANUAL_BACKUPS=no
    BACKUP_RETENTION_DAYS=14
    BACKUP_TIME=03:00

    # ======================================
    # Reverse Proxy (NGINX, HAProxy etc)
    # ======================================
    # PROXY=true: Always secure cookies. Use this if you are behind a proxy with SSL.
    # If you set this to true and access via IP:PORT over HTTP, your login will not work.
    # PROXY=false: Only secure over HTTPS. Use this if you are accessing GC by IP:PORT
    PROXY=false

    # ======================================
    # Web Port
    # ======================================
    # Change this to access your WebUI via a different port.
    WEB_PORT=3000
