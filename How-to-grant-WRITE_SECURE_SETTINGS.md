
### Note:  This is NOT rooting. This will not void the device warranty.

---
### TLDR: Execute `adb shell pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS`
--- 



ADB Procedures using a PC:
----------------------
#### 1. Enable developer mode in phone's settings

<details>
 <summary>More</summary>

  > Go to **Settings** > **About phone** > **Software information_** and tap **Build number** multiple times until the developer mode is enabled.

  > <img src="https://github.com/user-attachments/assets/85814f36-f2cc-48c4-8c01-ce9d9aadb439" width=40% height=40%> 

</details>


#### 2. Enable USB debugging
<details>
 <summary>More</summary>
  
 > Go to **Settings** > **Developer options** (can also be **Settings** > **System** > **Developer options** on older android versions), scroll down and find **USB debugging** option.

 > <img src="https://github.com/user-attachments/assets/42c91f13-8a02-43c1-b91d-19554691f4ff" width=40% height=40%> 

</details>


#### 3. Download ADB on your computer
<details>
 <summary>More</summary>

 >  Download ADB (`platform-tools`) to your computer:
    for [Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) |
    for [Mac](https://dl.google.com/android/repository/platform-tools-latest-darwin.zip) |
    for [Linux](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)
    
 >  Extract the downloaded zip file.
</details>

#### 4. Navigate inside the `platform-tools` folder that you extracted on Windows Explorer or Finder(macOS)

#### 5. Open the command-line interface

<details>
 <summary>More</summary>

##### For Windows: Open up CMD

 >  Type `cmd` in the address bar and press enter.  This will open Windows Command Prompt.

 > <img src="https://github.com/user-attachments/assets/a9fe7823-f8d9-48da-812f-a38e8869b2d8" width=70% height=70%>  

##### For MacOS: Open up Terminal

 >  Search `Terminal` from Launchpad and run it.

 >  Run `sudo -s` and type your user password. **The terminal won't display how much characters you type, it'll remain blank.**

 >  Run `export PATH=.:$PATH`

 >   Without this, you will get `adb: command not found` errors.
</details>

#### 6. Connect your phone to your computer

<details>
 <summary>More</summary>

>* Your phone will prompt **Allow USB debugging** if it's the first time being connected on USB debugging mode.  Tap **OK**.

> <img src="https://github.com/user-attachments/assets/85121786-68d5-46f5-b9ac-cb15cbe222ac" width=40% height=40%>  

>* Check the connection by entering the following command followed by an enter. It should show your device ID if successfully connected.

> ```adb devices```
 
> <img src="https://github.com/user-attachments/assets/de66390d-12b7-4a7c-a7db-853049db5603" width=55% height=55%/>

>For macOS:  ```./adb devices ```
 
 > If your device fails to connect to your computer, try connecting it a different USB port and/or using a different USB data cable. If still not connecting, your computer is possibly missing the USB driver for your phone. Check [here to download OEM USB drivers](https://developer.android.com/studio/run/oem-usb#Drivers). Once installed, reboot your PC and redo step no. 6. 
</details>
 
#### 7. Execute grant WRITE_SECURE_SETTINGS command

<details>
 <summary>More</summary>

 >* When successfully connected, enter the following command and press enter.  If the command is executed properly, it will return blank.

 >```adb shell pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS```
 
> _Tip: Copy and paste above command for accuracy._

> <img src="https://github.com/user-attachments/assets/4b77620a-8e97-42a8-93ce-37cebb6bf91b" width=90% height=90%/>

> For macOS: ```./adb shell pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS ```
</details>


#### 8. You may now disable the USB debugging settings

<details>
 <summary>More</summary>

 >* If you don't need USB debugging, it's recommended to disable it to avoid potential unwanted access.

 >* Go to **Settings** > **Developer options**, scroll down a page and disable **USB debugging** option.

#### That's it!**
</details>

<details>

 <summary>VIDEO GUIDE</summary>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=5lFPUqMC-Bc" target="_blank"><img src="http://img.youtube.com/vi/5lFPUqMC-Bc/0.jpg" 
alt="VIDEO GUIDE" width="240" height="180" border="10" /></a>
</details>

----------------------

ADB Procedures Without Using a PC:
----------------------
<details>


 * You can install [LADB](https://github.com/tribalfs/LADB/releases/tag/v2.3.1), follow its setup guide and execute the following command:

     `pm grant com.tribalfs.gmh android.permission.WRITE_SECURE_SETTINGS`

* [VIDEO WALKTHROUGH](https://youtu.be/kXYnisKEVS0)

    Note: Setting up LADB sometimes requires few attempts to be successfully paired. Rebooting the device maybe needed.

</details>

----------------------

### You don't have to repeat this process unless you completely uninstall the app and reinstall it.

----------------------

### [Check Galaxy MaxHz features here](https://github.com/tribalfs/GalaxyMaxHzPub/blob/master/README.md)
