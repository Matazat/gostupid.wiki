From the Minecraft main menu click the Mods button and then the Open Mods Folder button in the bottom left, it should open your **C:\Users\\\___\AppData\Roaming\\\.minecraft\mods** folder.

Go up a level to the **.minecraft** folder, right click in this folder and select SVN Update.

![](https://i.imgur.com/xowScr5.png)

A confirmation window should pop up, hit OK.

The server should now have a green checkmark in the server browser. You need to fully restart Minecraft if it was already running.

***

### Troubleshooting

If you get an error about conflicts while running the update, click OK and look at the **mods** and **config** folders. Delete anything with the yellow symbol and then run SVN Update again.

After you've connected to the server once you'll probably have files under **config** with red symbols. Those are client-side files that were generated on your PC that the server doesn't have, and you don't need to worry about them.

If these steps don't work, try deleting all the contents of your **mods** and **config** folders under .minecraft and then run SVN Update again. 