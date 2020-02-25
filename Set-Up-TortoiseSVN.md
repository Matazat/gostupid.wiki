Go download and install TortoiseSVN

https://tortoisesvn.net/downloads.html

![](https://i.imgur.com/WJ30dfZ.png)

Let it keep all the default settings during install


From the Minecraft main menu click the Mods button and then the Open Mods Folder button in the bottom left, it should open your C:\Users\\\___\AppData\Roaming\\\.minecraft\mods folder

Go up a level to the .minecraft folder, right click in this folder and select SVN Checkout
![](https://i.imgur.com/7vKGHFx.png)

URL of repository: https://github.com/Matazat/gostupid.git/trunk
Checkout directory: remove the "/gostupid" from the end, the last part should be /.minecraft

![](https://i.imgur.com/ickGZRp.png)

If a window asks to Check Out or Cancel, click Check Out

A window should pop up showing that you downloaded a bunch of .jar files, click OK

Go up to the .minecraft folder level and do an SVN Checkout on the "config" folder as well

URL of repository: https://github.com/Matazat/gostupid/trunk/config

![](https://i.imgur.com/FjBEzrb.png)

You're done! You should be able to see a green checkmark on the Minecraft server, which means you're good to go.

