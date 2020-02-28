Navigate to %appdata%\\\.minecraft, right click in this folder and select SVN Update.

![](https://i.imgur.com/xowScr5.png)

A confirmation window should pop up, hit OK.

The server most likely will always display a red X for you, but you should be able to connect anyway.

***

### Troubleshooting

If any mod asks you to update when you launch Minecraft, click No or Always Ignore or whatever.

If you get an error about conflicts while running the SVN Update, click OK and look at the **mods** and **config** folders. Delete anything with the yellow symbol and then run SVN Update again.

After you've connected to the server once you'll probably have files under **config** with red symbols. Those are client-side files that were generated on your PC that the server doesn't have. Just leave them be.

If these steps don't work, try deleting all the contents of your **mods** and **config** folders under .minecraft and then run SVN Update again. If that still doesn't work, delete the contents of **mods** and **config** as well as the **.svn** folder and then start from the SVN Checkout step again. The **.svn** folder is hidden by default, so you may need to turn "Show Hidden Files and Folders" on in your Windows settings. 