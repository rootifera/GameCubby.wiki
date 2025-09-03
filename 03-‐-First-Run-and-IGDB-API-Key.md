## IGDB API Key

This application uses IGDB API for populating game data. You will need a free Twitch account (yeah, sorry). Please follow the instructions from their documentation. It is an easy process. You will get a "client ID" and a "secret". 

https://api-docs.igdb.com/#getting-started

## Starting the application. 

Once you have .env file ready you can use update.sh for starting the application. 

`` ./update.sh ``

![alt](https://i.gyazo.com/eb31ae6b71b5163d2ae58e936612d43d.png)

## Accessing the WebUI

At this point you should be able to access your application via http://YOUR_IP_ADDRESS:3000

You should see the First Run page, where you set your credentials and IGDB 

![alt](https://i.gyazo.com/761daab3265d88b272f41ea357a3a9a1.png)

The form is mainly for adding your credentials and some basic settings. These settings can be changed in the Admin Menu later. Query limit is set to 50 as a safe limit, you can probably bump that up to 100 without any issues but I highly recommend not exceeding 200. You probably won't need that anyway. 

Enable Public Downloads is for File Management. You can upload files for the games. These can be game saves, patches etc. Enabling Public Downloads will let anyone accessing your webUI download the files you attached to your games. I'd recommend keeping that off unless you need otherwise. 
