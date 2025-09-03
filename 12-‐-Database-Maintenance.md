Just like any other database application, you will need to backup your database and in some cases (hopefully never) you would need to restore from one of your backups. Here are the options.

## Backup Options

The backup options are set in the .env file. 

```AUTOBACKUPS=yes
CLEAR_MANUAL_BACKUPS=yes
BACKUP_RETENTION_DAYS=14
BACKUP_TIME=03:00```

AUTOBACKUPS (yes/no): This will enable automated daily backups. 
CLEAR_MANUAL_BACKUPS (yes/no): If you set this to yes, your manual backups will be deleted after the retention days.
BACKUP_RETENTION_DAYS(days in number): Sets how long the backups files will be kept.
BACKUP_TIME(HH:MM): Sets when the database backup will be taken. This is in UTC (I'm not 100% sure).

## Backup and Download

This option takes a backup of your current database, name it as "backup_gamecubby_YYYYMMDD_HHMMSS.dump" and auto downloads into your computer. You can do that whenever you want, as often you want. This is a good option for having backups outside of where you run your application. I'd advice to do that maybe once a week, if your library changes very often.

![alt](https://i.gyazo.com/ed7a42944f0e211b590cc4c3f3a423aa.png)

## Backup to Storage

This option takes a backup directly into the applications storage. This is often useful when you are planning to make a big change or delete some games. You can take a backup here, and if things go wrong you can quickly restore the database. 

At the top of this page you will see a button called "Ensure maintenance user". This is for creating the database backup user. Normally this user gets created automatically but in some occasions it might be missing. If you are having trouble creating backups please use this button first and then click Start Backup. 

Once you start the backup process, you will see some log output in the middle section of the page. 

And finally at the bottom of the page you can see all the manual and automated backups in the application storage. 

![alt](https://i.gyazo.com/4c9c1b8c47806da853e9b9c8791e8ef1.png)

