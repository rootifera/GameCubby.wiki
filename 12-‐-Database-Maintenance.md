Just like any other database application, you will need to backup your database and in some cases (hopefully never) you would need to restore from one of your backups. Here are the options.

## Backup Options

The backup options are set in the .env file. 

- **AUTOBACKUPS (yes/no):** This will enable automated daily backups.
- **CLEAR_MANUAL_BACKUPS (yes/no):** If you set this to yes, your manual backups will be deleted after the retention days.
- **BACKUP_RETENTION_DAYS(days in number):** Sets how long the backups files will be kept.
- **BACKUP_TIME(HH:MM):** Sets when the database backup will be taken. This is in UTC (I'm not 100% sure).


## Backup and Download

This option takes a backup of your current database, name it as "backup_gamecubby_YYYYMMDD_HHMMSS.dump" and auto downloads into your computer. You can do that whenever you want, as often you want. This is a good option for having backups outside of where you run your application. I'd advice to do that maybe once a week, if your library changes very often.

![alt](https://i.gyazo.com/ed7a42944f0e211b590cc4c3f3a423aa.png)

## Backup to Storage

This option takes a backup directly into the applications storage. This is often useful when you are planning to make a big change or delete some games. You can take a backup here, and if things go wrong you can quickly restore the database. 

At the top of this page you will see a button called "Ensure maintenance user". This is for creating the database backup user. Normally this user gets created automatically but in some occasions it might be missing. If you are having trouble creating backups please use this button first and then click Start Backup. 

Once you start the backup process, you will see some log output in the middle section of the page. 

And finally at the bottom of the page you can see all the manual and automated backups in the application storage. 

![alt](https://i.gyazo.com/4c9c1b8c47806da853e9b9c8791e8ef1.png)

## Restore Database

In this page you can restore to an existing backup. The backup file must be in the storage. So if you have a manual backup that you downloaded and restore to that one, you would need to upload the storage/backups folder.

Otherwise, the process is very simple. First you will need to activate the maintenance mode. This will block API from accessing the database. During the maintenance window please do not navigate away from the Restore Database page, but if you do you can always go back in your browser and access the page. While the maintenance mode is enabled all other pages will display a maintenance notification. 

Once the maintenance mode is enabled then you can select a backup to restore from the file list in the middle and click restore. Here you also have an option to take a final backup before the restore. This is auto-enabled and I'd recommend keeping it enabled, just in case. 

Finally, when the backup restoration is complete, you can disable the maintenance mode and use the application as normal. 

In some cases you might need to restart the application but in most cases everything should work as normal. You might still see some old data because of the browser cache but it should refresh quickly. 

![alt](https://i.gyazo.com/3a44ce3870fa43e04ff00bd54c4f809f.png)