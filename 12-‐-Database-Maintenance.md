Just like any other database application, you will need to back up your database, and in some cases (hopefully never) you may need to restore from one of your backups. Here are the options.  

## Backup Options

The backup options are set in the `.env` file:  

- **AUTOBACKUPS (yes/no):** Enables automated daily backups.  
- **CLEAR_MANUAL_BACKUPS (yes/no):** If set to yes, manual backups will be deleted after the retention period.  
- **BACKUP_RETENTION_DAYS (number):** Sets how long backup files will be kept.  
- **BACKUP_TIME (HH:MM):** Sets when the database backup will be taken. This is in UTC (I’m not 100% sure).  

## Backup and Download

This option creates a backup of your current database, names it `backup_gamecubby_YYYYMMDD_HHMMSS.dump`, and automatically downloads it to your computer. You can do this whenever you want, as often as you want.  

It’s a good way to keep backups outside of the environment where you run the application. I’d recommend doing this about once a week, or more often if your library changes frequently.  

![alt](https://i.gyazo.com/ed7a42944f0e211b590cc4c3f3a423aa.png)

## Backup to Storage

This option creates a backup directly in the application’s storage. This is often useful when you are about to make big changes or delete some games. You can take a backup first, and if something goes wrong you can quickly restore the database.  

At the top of this page, you’ll see a button called **Ensure maintenance user**. This creates the database backup user. Normally this user is created automatically, but in some cases it might be missing. If you have trouble creating backups, use this button first, then click **Start Backup**.  

Once you start the backup process, you’ll see log output in the middle of the page. At the bottom, you can view all manual and automated backups stored in the application.  

![alt](https://i.gyazo.com/4c9c1b8c47806da853e9b9c8791e8ef1.png)

## Restore Database

On this page, you can restore your database from an existing backup. The backup file must already be in storage. For example, if you want to restore from a manual backup you previously downloaded, you’ll need to upload it back into the `storage/backups` folder.  

The process is simple:  

1. Activate **maintenance mode**. This blocks the API from accessing the database. While in maintenance mode, do not navigate away from the Restore Database page. If you do, you can still return via your browser. While enabled, all other pages will display a maintenance notification.  
2. Once maintenance mode is active, select a backup from the file list and click **Restore**.  
3. You’ll also see an option to take a final backup before restoring. This is enabled by default, and I recommend leaving it that way.  
4. When the restoration completes, disable maintenance mode and continue using the application as normal.  

In some cases, you may need to restart the application, but usually everything should work fine. You might see some old data briefly due to browser caching, but it should refresh quickly.  

![alt](https://i.gyazo.com/3a44ce3870fa43e04ff00bd54c4f809f.png)
