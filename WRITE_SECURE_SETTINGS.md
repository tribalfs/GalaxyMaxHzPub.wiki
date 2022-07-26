
# How to grant WRITE_SECURE_SETTINGS to Galaxy MaxHz using ADB. 

### Note: This is NOT the same as rooting.

---
### TLDR: Execute `adb shell pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS`
--- 



ADB Procedures using a PC:
----------------------
#### VIDEO GUIDE

<a href="http://www.youtube.com/watch?feature=player_embedded&v=5lFPUqMC-Bc" target="_blank"><img src="http://img.youtube.com/vi/5lFPUqMC-Bc/0.jpg" 
alt="VIDEO GUIDE" width="240" height="180" border="10" /></a>

### 1. Enable developer mode in phone's settings
<details>
 <summary>How?</summary>

  > Go to `Settings` > `About phone` > `Software information` and tap `Build number` multiple times until the developer mode is enabled.

  > <img src="https://github.com/tribalfs/GalaxyMaxHzPub/blob/main/about_phone.jpg" width=15% height=15%> 
</details>


#### 2. Enable USB debugging
<details>
 <summary>How?</summary>
  
 > Go to `Settings` > `Developer options` (can be `Settings` > `System` > `Developer options` on older android versions), scroll down and find `USB debugging` option.

 > <img src="https://github.com/tribalfs/GalaxyMaxHzPub/blob/main/usb_debugging.jpg" width=15% height=15%> 
</details>


#### 3. Download ADB on your computer
<details>
 <summary>How?</summary>

 >  Download ADB (platform-tools) to your computer:
    for [Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) |
    for [Mac](https://dl.google.com/android/repository/platform-tools-latest-darwin.zip) |
    for [Linux](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)
    
 >  Extract the downloaded zip file.
</details>

#### 4. Navigate inside the `platform-tools` folder that you extracted on Windows Explorer or Finder(macOS)

#### 5. Opening the command-line interface

<details>
 <summary>How?</summary>

##### For Windows: Open up CMD

 >  Type `cmd` in the address bar and press enter.  This will open Windows Command Prompt.

 > <img src="https://github.com/tribalfs/GalaxyMaxHzPub/blob/main/opening_cmd.png" width=45% height=45%>  


##### For MacOS: Open up Terminal

 >  Search `Terminal` from Launchpad and run it.

 >  Run `sudo -s` and type your user password. **The terminal won't display how much characters you type, it'll remain blank.**

 >  Run `export PATH=.:$PATH`

 >   Without this, you will get `adb: command not found` errors.
</details>

#### 6. Connecting your phone to your computer

<details>
 <summary>How?</summary>

>* Your phone will prompt `Allow USB debugging` if it's the first time being connected on USB debugging mode.  Tap `OK`.

> <img src="https://github.com/tribalfs/GalaxyMaxHzPub/blob/main/usb_debugging_prompt.jpg" width=15% height=15%>  

>* Check the connection by entering the following command followed by an enter. It should show your device ID if successfully connected.

> ```adb devices```
 
> <img src="https://github.com/tribalfs/GalaxyMaxHzPub/blob/main/adb_devices.png" width=55% height=55%/>
 
>For macOS:  ```./adb devices ```
 
 > If your device fails to connect to your computer, try connecting it a different USB port and/or using a different USB data cable. If still not connecting, your computer is possibly missing the USB driver for your phone. Check [here to download OEM USB drivers](https://developer.android.com/studio/run/oem-usb#Drivers). Once installed, reboot your PC and redo step no. 6. 
</details>
 
#### 7. Actual granting of WRITE_SECURE_SETTINGS permission to Galaxy Max Hz

<details>
 <summary>How?</summary>

 >* When successfully connected, enter the following command and press enter.  If the command is executed properly, it will return blank.

 >```adb shell pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS```

> <img src="https://github.com/tribalfs/GalaxyMaxHzPub/blob/main/write_secure_settings.png" width=55% height=55%/>![write_secure_settings]

> For macOS: ```./adb shell pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS ```
</details>


#### 8. You may now disable the USB debugging settings

<details>
 <summary>How?</summary>

 >* If you don't need USB debugging, it's recommended to disable it to avoid potential unwanted access.

 >* Go to `Settings` > `Developer options`, scroll down a page and **disable** `USB debugging` option.

#### That's it!**
</details>

----------------------

### Alternative method
<details>
 <summary>How?</summary>

If you are using [LADB](https://play.google.com/store/apps/details?id=com.draco.ladb) app:
 * Execute `pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS`
</details>

----------------------

### You don't have to repeat this process unless you completely uninstall the app and reinstall it.


