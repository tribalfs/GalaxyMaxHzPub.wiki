### 1. Why is it that we can't download this app in play store and how do we know it's safe?  Why it's a single device license?  If I can't pay using Paypal, are there other payment options? The app also prompts `This app was built for an older version of Android...` when opened (for first time).  

<details>
 <summary>Click to show</summary>

> This app targets older android sdk in order to set refresh rates without root requirement.  Unfortunately, play store doesn't anymore allow us to publish app targeting such older sdk.  This is the same reason why it prompts `This app was built for an older version of Android...` when opened for the first time. Just ignore it and click Ok. If OK button is not visible, just tap the blank space on the lowest portion of the dialog. It should not show again.
>If you doubt if it's safe, you can scan it with any virus scanner like [virustotal](http://www.virustotal.com/), [metadefender](http://www.metadefender.opswat.com/), with Samsung's built-in threat scanner powered by McAfee or Google Play Protect scanner.

> If google play protect will prompt during install that the app is built for older version of android and doesn't include the latest privacy protections, you can ignore it and proceed to the installation. For privacy related concern, please refer to [FAQ No. 3](https://github.com/tribalfs/GalaxyMaxHzPub/wiki/Frequently-Asked-Questions-%28FAQs%29/_edit#3-what-android-permissions-are-being-used-by-the-app--why-does-this-app-require-accessibility-service-permission--what-data-does-it-access).

> #### Why it's a single device license?
> Short answer: It is not capable of determining who the owner of the device is.

> Being a non-Google Play published app, GMH doesn't have an access to Google Play Billing service which provides a developer ways of validating if the device (where his app is installed to) is associated to the google account which already purchased its license. GPB system does the management of these licenses.  GMH can not implement this as the implementation requires app to be published in Google Play Store. It is not capable of determining what google account is associated to the device it was installed to. Thus, it doesn't have a way of validating ownership and therefore can not implement licensing on per user/account basis.

> #### If I can't pay using Paypal, are there other payment options?
> If you want to get GMH Premium features and/or support GMH development but Paypal is not available in your place, you can pay using Google Play Store.
> Just install GMH Donation app from Google play store and use it to pay.  The activation code will be provided in the donation app which you can you use to activate Galaxy MaxHz on the device. In rare circumstances, the activation code may not be shown in the donation app. In this case, just use the Google Play Order Number as the activation code. It is the same as the activation code. 

<a href='https://play.google.com/store/apps/details?id=com.tribalfs.gmh_donate&pcampaignid=pcampaignidMKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1'><img src='https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png' width='25%' height='25%' alt='Get it on Google Play'/></a>
> Note: The price might be slightly higher due to the relatively higher tax imposed on play store.

</details>


### 2. I could not find activation code email in my inbox or I forgot to backup my activation code, what should I do?

<details>
 <summary>Click to show</summary>

> If you purchased via Paypal, activation code email is sent immediately after you purchased. If it's not in your inbox, it may went to your spam folder. If you lost it, please send us your paypal email address or paypal receipt to retrieve your activation code.`

> If you purchased via Google Play Store donation app, just use the GP Order Number* sent to you by Google . It's the same as the activation code. If you lost the email, you can check your [GP purchase history](https://pay.google.com/gp/w/u/0/home/activity) to retrieve the Order Number (or transaction Id).

> *Format should be GPA.1234-1234-1234-12345 or GPA12341234123412345
</details>

### 3. What android permissions are being used by the app?  Why does this app require Accessibility Service permission?  What data does it access?

<details>
 <summary>Click to show</summary>

> Permissions
> * WRITE_SECURE_SETTINGS. Required primarily for switching and overriding motion smoothness mode. Other features requiring it is provided in the app. This needs to be manually granted using ADB.
> * FOREGROUND_SERVICE. Basic android permission to be able to run background service (needed for most of the features)
> * EXPAND_STATUS_BAR. Needed for auto SENSORS OFF feature
> * INTERNET. Basic android permission to access internet - needed for fetching refresh rate profiles from backend, license validation and app update.
> * ACCESS_NETWORK_STATE. Basic android permission needed to check if device is connected to an internet - needed for Net Speed Indicator.
> * READ_SYNC_SETTINGS/WRITE_SYNC_SETTINGS. Needed to enable/disable autosync settings.
> * REQUEST_IGNORE_BATTERY_OPTIMIZATIONS. To show request to allow app to ignore battery optimization to prevent it from being killed by the system
> * RECEIVE_BOOT_COMPLETED. To initialize some features that needed to be applied or run automatically after the device is booted
> * ACCESSIBILITY_SERVICE. Needed primarily to identify apps that is/are currently opened/operated - needed for adaptive refresh rate mod to properly switch refresh rates (see How the Adaptive refresh rate mod works? section below). This is also needed for better stability of features which are requiring background service. This can be manually toggled in the phone settings or is automatically enabled once WRITE_SECURE_SETTINGS is granted to the app. You can turn off the accessibility service when not using features that require it. You will be notified what those features are when turning off the accessibility service.

> Data usage and collection. 
> * No personal data is being collected by the app. Device information being used are only those required for device identification and license validation. When premium license is purchased via paypal, buyer's name and email address is provided by paypal and is solely use for sending activation email and license validation.
</details>

### 4. I have a modified ROM, will this app work?

<details>
 <summary>Click to show</summary>

> The app may or may not work depending on app's dependencies modified. Tweaks that modify the device model number will cause bugs on the app including the license verfication. Important: Don't restore app from backup (i.e. always fresh install) to avoid license verification issue and other issues.

</details>

### 5. I am on adaptive or high refresh rate mode, but why my refresh rate stays at 60hz on some apps like google maps, waze, camera and some other apps and games even if I set a higher max refresh rate?

<details>
 <summary>Click to show</summary>

> Some apps are either (1) blacklisted by the android system to not use the high refresh rates due to compatibility reasons, (2) sets its own preferred refresh rate or (2) controlled by Samsung's game optimizing service (game launcher). GMH app can't force these apps to use higher refresh rates.
</details>


### 6. Why some refresh rates are not available on my device?

<details>
 <summary>Click to show</summary>

> Availability of certain refresh rates is dependent on hardware support and must also be enabled by the manufacturer. The refresh rates shown in the Resolutions and Refresh Rate Profiles section of the app are the ones that are enabled.

> However, in rare circumstances their might be error on these values read by the app from the device. If you are certain that it's missing one or more refresh rates, please report it to us so we can override these values.
</details>

### 7. How does GMH Adaptive Mod work? 

<details>
 <summary>Click to show</summary>

> For those devices that do NOT have the Samsung's stock Adaptive refresh rate mode, GMH's own Adaptive Mod is applied.

> For those devices which support Samsung's stock adaptive refresh rate, the stock adaptive refresh rate is applied 'AS IS' even when the max/peak refresh rate is changed. GMH Adaptive Mod is only applied when overriding the default minimum refresh for adaptive to a lower value.

> GMH Adaptive Mod aims to replicate the stock adaptive mode behavior. It's design not to only detect touches but also the changes on the views being displayed on screen similar to Samsung's stock adaptive implementation. Please note though that GMH Adaptive Mod has some limitations like it's not being able to detect videos playing (no android API available for 3rd party apps) - it only adjust the refresh rate based on the video app's manifest declaration as being a video app. But not all video apps has this manifest declaration. It may also not able to detect continuous touch gestures and S-Pen continuous writings on some apps surface or views.  Please use the **Per-App** settings feature of Galaxy MaxHz to adjust refresh rate to desired (v8+).
</details>

### 8. Why sometimes I notice my color shift when refresh rate switches in low brightness? What's the workaround?

<details>
 <summary>Click to show</summary>

> On certain low brightness conditions, some users may notice some slight flickers on the display when the refresh rate switches. This is a display calibration issue - dependent on how the manufacturer has finely tuned the consistency of gamma curves across the different refresh rates. Our eyes are more sensitive to it on darker environment. The level of brightness varies on how finely the manufacturer has calibrated the display (panel technology is a major factor).

> This is an issue that GMH can't solve directly. However, you can use GMH brightness threshold for adaptive mod as a workaround which will automatically pause the Adaptive mod when screen brightness falls below the set threshold.
</details>

### 9. The lowest Hz my device supports is 48Hz. However, while watching videos refresh rate only goes down to 60Hz even if I set minimum refresh rate to 48Hz.

<details>
 <summary>Click to show</summary>

> On video apps like youtube, the video playback refresh rate is set to best compatible refresh rate available. For 30fps/60fps videos (which most youtube videos are), these are played using 60Hz. For 24fps or 48fps videos, refresh rate will go down 48Hz.
</details>

### 10. Refresh rate keep switching down while playing a GAME.

<details>
 <summary>Click to show</summary>

> While using Adaptive Mod, Galaxy MaxHz pauses refresh rates when it detects an application being opened is a Game. This is to preserve input responsiveness and smoothness while playing. Galaxy MaxHz solely relies on [CATEGORY_GAME](https://developer.android.com/reference/android/content/pm/ApplicationInfo#CATEGORY_GAME) declaration found in the game app's manifest as it's only option.  However, there are some games that do not have this manifest declaration specially those which are installed not directly from Play Store.  For this case, you can use the `Per-App `settings of Galaxy MaxHz to adjust its refresh rates to desired (added in v8.0.0).

> Important Note:
> When you are using "Priority Mode" in Game Launcher, you should add GMH to the excluded list in order to keep it's background service from being killed when opening a game. Not adding GMH to this list can cause abnormal behavior while gaming.
</details>


### 11.  The "Show refresh rate" tool found in "Developer option" shows faster switching down of refresh rate when compared to what is shown in the app's "Refresh rate monitor". Why?

<details>
 <summary>Click to show</summary>

> The Refresh rate monitor in GMH is implemented using the official API provided by android by registering a [DisplayManager.DisplayListener](https://developer.android.com/reference/android/hardware/display/DisplayManager#registerDisplayListener(android.hardware.display.DisplayManager.DisplayListener,%20android.os.Handler)) to listen from [DisplayListener.onDisplayChanged](https://developer.android.com/reference/android/hardware/display/DisplayManager.DisplayListener#onDisplayChanged(int)) callback and outputting the refresh rate queried via [Display.getRefreshRate](https://developer.android.com/reference/android/view/Display#getRefreshRate()) as described in this [article](https://android-developers.googleblog.com/2020/04/high-refresh-rate-rendering-on-android.html#fnref2). 

> Why does the switching down timing differs from the what is shown in Show refresh rate in dev option in my Samsung phone?  We don't know yet. This is an inconsistency issue of the API being used which we do not found any documentation addressing this.   Both were used to be consistent in Android 11. 
</details>

### 12. I can't see CQHD+(custom QHD) resolution option on my Note20 Ultra or S20 series device?

<details>
 <summary>Click to show</summary>

>If it's not shown in the app, just click the "Reload Profile" in the 3-dot menu while connected to the internet to load profiles from our backend containing such resolution. The backend copies of the resolution and refresh rate profiles have the following additional resolution:
> Note 20 Ultra: 3087x1439 @ 48/60/96/120 hz
> S20/S20+/S20Ultra: 3180x1431 @ 60/96/120 hz

> Note: The CQHD+ resolution (as well as the system pre-defined resolutions) is applied by using the hidden android IWindowManager api (equivalent to "adb shell wm size .." command in adb). How the system or applications handle custom resolutions varies and not guaranteed and beyond control of GMH. Apps that strictly observed pre-defined system resolutions (i.e. using display modes) will not benefit on this.

> **Caution!! It's highly discourage to use this tweak on OneUI4+. CQHD causes displayed UI to shrink after reboot or long sleep that causes difficulty on entering the lockscreen**.

</details>


### 13. Adaptive Mod or Per-app settings stopped working after a long idle or after reboot

<details>
 <summary>Click to show</summary>

> In rare cases, GMH background process is being destroyed by the system. To avoid this, grant allow background activities or ignore battery optimization  to GMH. If you are using Priority Mode in Game Launcher, adding GMH to the excluded list is required.
> On some device, ensure to allow or add Galaxy MaxHz in the device Autostart settings.

> If the issue still persists, GMH might be crashing on your device. If this is the case, please provide us the crashlog (refer to Questions and Bug Reports section on how)
</details>

### 14. How to check if power saving mode and auto disable sync working on screen off?

<details>
 <summary>Click to show</summary>

> You can execute the following command in adb after ~10 secs. of turning off the screen.
> 
> `adb shell dumpsys content`
> 
> This will return a lengthy output, just scroll back to the first few lines.
> You can see like this:
> ```Data connected: true
> Battery saver: true
> Background network restriction: disabled
> Auto sync: u0=false```

> Alternatively, you can confirm power saving using any of the following:
> Set AOD to show always, and enable turn-off AOD on power saving settings. AOD should be gone after ~10secs. of turning off the screen.
> 
> `adb shell settings global get low_power`

> The output should be `1`.
</details>

### 15. How to setup GMH with [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm)? Can I assign different refresh rate or refresh rate mode on per-app basis?

<details>
 <summary>Click to show</summary>

> Creating the Tasks (the actions to perform) 

> * Tap the (+) button inside Tasker's TASKS tab and give it a name. Inside the Task Edit window, add GMH Action by clicking (+) button > Plugin > Galaxy Max Hz.

> * Inside Action Edit window, expand the configuration section to see the tasker settings/variables used by GMH. Take note of them.

> * Go back to Task Edit window and set a value to each of the variable that you want to use by clicking (+) button > Variables >Variable Set > enter the variable name and a corresponding valid value.

> * After adding all the variable set actions you need, move the GMH action to the last row (i.e. after all the variable set actions). Tip: Tap, hold and drag to re-order.

> * Test the task you created by clicking the ▶️ button at the bottom.

> * Repeat above to create additional GMH tasks for different set of configurations/variables.

>  Create a Profile (what triggers the task) 

> * Tap the (+) button found inside Tasker's PROFILES tab to create a profile. You can select different types of profile including application-opened triggers and event triggers.
> This will not be explained in details here - just explore it.

> * Once you created a profile, it will prompt you to link it to the task that you created in step 1.~~

> ~~How to assign different refresh rate or refresh rate mode to different apps.~~
> ~~If you want to override the default behavior for certain apps, just create an Application-Activity Profile(Trigger) for each of the apps that you want in Tasker's Profile tab~~

> ~~Following step 1 above, create one or more tasks for each set of GMH configurations that you want to apply including a task for your default set of GMH configuration.~~

> ~~After creating the needed tasks, go to the PROFILES tab > Tap the (+) button > Application > Select the application(s) that you want to trigger the task (GMH configurations) that you created*** > Select Activity button at the bottom > Hit the back button.~~

> ~~It will then prompt you to link a task - select the task that you want to apply for the selected application(s). After that, long-pressed the linked task > select Add Exit Task > select the task for your default GMH configuration.~~

> ~~That's it. Repeat the same procedures for a different app or set of apps that you want to apply different GMH configurations.~~

 <img src="https://play-lh.googleusercontent.com/jGky_x43S-Tf8A2UruPWoeiVh3kHJbte_foM_4tIr9KIcXpjZkjmVmD3XBWbkOfAXus" width=200 height=140>
 <img src="https://play-lh.googleusercontent.com/S9dhlTOF3URDqz6tSAy8SW6pn8maXZNYlwUQ4xURrqRP7ABHKn0egRlDwNyNFfwG9CA" width=200 height=140>
<img src="https://play-lh.googleusercontent.com/Yz-KBG-rd9sdnRmOviv4-xjFtBnmq_WLYBWZ8oHDwQNC28EU2Tjfb5WoJs4egDYtvs4" width=200 height=140>


>  **Update: `Per-app` settings feature is added to Galaxy MaxHz starting v8.0.0**
</details>

### 16. If I uninstall the app, will it restore the phone to its stock settings?

<details>
 <summary>Click to show</summary>

> Yes, just set the max hz and min hz back to the default values and disable all screen off mods before uninstalling. 

</details>


### 17. Why is it that when I enable Auto SENSORS OFF, the notification panels gets expanded very quickly every time I unlock the device ? Can you make Auto SENSORS OFF deactivate when the screen turns on instead of device unlock?


<details>
 <summary>Click to show</summary>

> Unfortunately, it is not possible to disable SENSORS OFF while device is locked. This android feature is restricted not to be turned-off with locked screen.

```
@Override
public void setIsEnabled(boolean isEnabled) {
  // Don't allow sensors to be reenabled from the lock screen.    if (mIsEnabled && mKeyguardManager.isKeyguardLocked()) {
     return;
  }
  mMetricsFeatureProvider.action(getApplicationContext(), SettingsEnums.QS_SENSOR_PRIVACY, isEnabled);
  mIsEnabled = isEnabled;
 mSensorPrivacyManager.setSensorPrivacy(isEnabled);
 }
```
> Since the api behind android's SENSORS OFF feature is highly restricted and inaccessible by 3rd party on stock roms, GMH's Auto SENSORS OFF option is implemented using touch simulations on the Sensors Off tile which require the notification panel to be expanded when switching this tile on and off. Thus, requiring to put the SENSORS OFF tile within the first 4 positions.

>Important: The method is already blocked in OneUI5.0
</details>


### 18. What is doze mode and how does quick-doze mod works?

<details>

> What is `Doze mode`? 

> It is a power-saving feature that reduces battery consumption by deferring apps\' background CPU and network activity when the device is idle and unplugged. Doze mode cycles between (1) the `actual doze` state and (2) the periodic and brief `maintenance window`.

> What is `Maintenance Window`(MW)? 

> It is a state in doze mode during which apps can complete pending works (network access, syncs, jobs, etc.), occurring after a certain interval (think of it as brief breaks from `actual doze` state). The MW interval doubles every new cycle. The longer the MW interval, the longer the device stays in the `actual doze` state, and the better the battery saving. 

> Doze mode may cause notification delays on some apps depending on their configurations. It will not affect SMS, Google\'s Firebase Cloud Messaging (FCM) high-priority messages, and apps for which battery optimizations are disabled.</string>


> Device benefits quick-doze mod better on short idles than on very long idles. On the latter, it may not differ much as device even on stock configuration will definitely go into doze mode (after it performed few checks of apps pending works and confirmed that the device is setting idle for long), this is specially if you configured many apps to deep sleep.  What quick-doze mod does is it make the device go directly into doze mode without doing the device idle checks that can repetitively run for minutes to hours. With quick doze mode, device can go to doze mode after ~2 mins of turning off the display (even if the device is moving). Of course the `maintenance window` interval you set will also matter.


>To check the device doze history, you can use this adb command: `adb shell dumpsys deviceidle`.  You will see it "Idling history" section of the command output.

</details>

### 19. My device was recently updated to OneUI6 and now I can't install GMH update and GMH settings don't stick.

<details>

### Installing/updating on OneUI6.0 (Android14)+:  
Starting OneUI6.0, installing/updating the app requires doing  it via ADB using this command:
`adb install --bypass-low-target-sdk-block [file path to the apk file]`  
**Ensure file path matches the actual location and filename of the apk file.**
e.g.:
#### Using a PC:
`adb install --bypass-low-target-sdk-block "C:\Users\tribalfs\Downloads\galaxy_max_hz_v8.1.apk"`, with the apk file located at
C:\Users\tribalfs\Downloads\galaxy_max_hz_v8.1.apk.    If you have no ADB setup yet, check [steps 1-6 in this guide](https://github.com/tribalfs/GalaxyMaxHzPub/wiki/How-to-grant-WRITE_SECURE_SETTINGS)

#### Without using a PC:
 `adb install --bypass-low-target-sdk-block /sdcard/galaxy_max_hz_v8.1.apk`, with the apk located in the root of your device internal storage.  You can install [LADB](https://github.com/tribalfs/LADB/releases/tag/v2.3.1) and follow its setup guide to enter _adb shell_. Move the downloaded gmh apk file to the root of your device internal storage and execute the above provided ADB command. [Video walkthrough](https://youtu.be/uWhj_q_YWDk)

#### Allow restricted settings
You also need to "Allow restricted settings" to the app. Otherwise, some Galaxy MaxHz settings won't stick.
Open Settings > Apps  > Galaxy MaxHz > Click top right menu  and Allow restricted settings.
Menu will be hidden once done. If you haven't done it yet but the menu is not shown, go to Settings > Accessibility and turn on > Galaxy MaxHz. It should show a prompt that you have to allow restricted settings first.  Then check again if the menu is already shown.

</details>