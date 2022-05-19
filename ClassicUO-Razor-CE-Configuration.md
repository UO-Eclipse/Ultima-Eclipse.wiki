# Configuring Razor Community Edition (Original Style Razor Assistant)

https://www.razorce.com

We are in the process of bringing in more supported client assistant types and automating the process a little cleaner for game launcher installation.  We'll soon have a launcher that will let you switch between any assistant you want!

Until then, follow the instructions below to get your classic style Razor back while running ClassicUO!

Notes:

- You can move your macros/scripts between installs by simply copy/pasting them in the same location as the previous install.
- Razor will load after you log into the client, this had us thinking it wasn't working for longer than I'd like to admit.


## Installation

### [Download Razor CE](https://www.razorce.com/download/)

Unzip the download, so that all files reside in `YOUR_UO_INSTALLATION/Data/Plugins/RazorCE`

![ClassicUO Plugins Folder Example](https://uoeclipse.com/img/wiki/cuoplugins.PNG)

#### Did I do it right?

An easy way to know if you did this correctly is to verify that Razor.exe exists at `YOUR_UO_INSTALLATION/Data/Plugins/RazorCE/Razor.exe`

## Configure ClassicUO

### If You Use The Ultima Eclipse Game Launcher _or_ ClassicUO.exe

Open `settings.json`, it typically resides in the same directory as your client.exe file for your Eclipse installation.  The file location really depends on your Ultima Online client setup.

Modify or add the example plugins declaration to the bottom of the `settings.json` file as pictured below.

```json
"plugins" : [
    ".//RazorCE//Razor.exe"
]
```

Open your client by using either the Ultima Eclipse Game Launcher, or by double-clicking ClassicUO.exe.  Razor will appear after you log in to Ultima Eclipse.


### If You Use ClassicUO Launcher (classicuoLauncher.exe)

If you launch your game by double clicking ClassicUOLauncher.exe, simply add RazorCE as a plugin from the ClassicUO application.


Launch your game client from ClassicUOLauncher.exe.  Razor will appear after you log in to Eclipse.


