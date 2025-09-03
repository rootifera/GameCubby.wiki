## IGDB API Key

This application uses the IGDB API for populating game data. You will
need a free Twitch account (yeah, sorry). Please follow the instructions
in their documentation---it's an easy process. You will receive a
**Client ID** and a **Secret**.

https://api-docs.igdb.com/#getting-started


## Starting the Application

Once you have the `.env` file ready, you can use `update.sh` to start
the application:

``` bash
./update.sh
```

![alt](https://i.gyazo.com/eb31ae6b71b5163d2ae58e936612d43d.png)


## Accessing the WebUI

At this point, you should be able to access your application via:

    http://YOUR_IP_ADDRESS:3000

You should see the **First Run** page, where you set your credentials
and IGDB configuration:

![alt](https://i.gyazo.com/761daab3265d88b272f41ea357a3a9a1.png)

The form is mainly for adding your credentials and some basic settings.
These settings can be changed later in the **Admin Menu**.

-   **Query Limit**: Set to 50 by default as a safe limit. You can
    probably raise it to 100 without issues, but I don't recommend going
    above 200. You likely won't need that anyway.
-   **Enable Public Downloads**: This relates to file management. You
    can upload files for games (e.g., saves, patches, etc.). If this
    option is enabled, anyone with access to your WebUI can download the
    attached files. I recommend keeping it off unless you specifically
    need it.
