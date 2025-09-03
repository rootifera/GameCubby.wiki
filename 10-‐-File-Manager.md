## Managing Files

This application comes with a file management support where you can upload files related to your games. You can access this feature by Admin Menu -> File Manager. Here you can see the standard search facility. 

![alt](https://i.gyazo.com/a5c9f0d397d22dc0195f51ce3efbda14.png)

Once you search and select a game you will see the File Manager window. In this window you can Download, delete or edit the label of an existing file or upload a new file. 

![alt](https://i.gyazo.com/136d43a5cf1ed3cf763fa96b90424662.png)

Once the files are added, you can see them at the bottom of the game detail page of the relevant game. 

![alt](https://i.gyazo.com/f9f6770324063519c4946c6f7fbd35f1.png)

## How it works

In the background, the application will create a folder based on the IGDB ID of the game. This way multiple copies of the same game will access the game files. For example, if you have three copies of Age of Empires, you will need to upload the files once, since they have the same IGDB ID, the files will be accessible from all three copies of the game in your library. 

For the custom games, as long as the name matches between multiple copies, they would share the files just like the IGDB match. 

This is how it looks in the filesystem, most likely you'll never need to see that:

IGDB:

![alt](https://i.gyazo.com/18785f24d2b129ff60aad692d35f1d68.png)

Custom Games:

![alt](https://i.gyazo.com/fb288186277764e800ec02dbeda62f58.png)