### Starting OneUI6.0(Android14), installing/updating the app requires doing  it via ADB using this command:
`adb install --bypass-low-target-sdk-block [path to the apk file]`  
_(Ensure file path matches the actual location and filename of the apk file)_

Examples:
#### Using a PC:
`adb install --bypass-low-target-sdk-block "C:\Users\tribalfs\Downloads\galaxy_max_hz_v8.1.apk"`,

 with the apk file located at C:\Users\tribalfs\Downloads\galaxy_max_hz_v8.1.apk.    If you haven't setup the ADB tool yet, follow the steps 1-6 of [How to grant WRITE_SECURE_SETTINGS](https://github.com/tribalfs/GalaxyMaxHzPub/wiki/How-to-grant-WRITE_SECURE_SETTINGS) which you will also need to do after installing the app.

#### Without using a PC:
 `adb install --bypass-low-target-sdk-block /sdcard/galaxy_max_hz_v8.1.apk`, 

with the apk located in the root of your device internal storage.  You may install [LADB](https://github.com/tribalfs/LADB/releases/tag/v2.3.1) and follow its setup guide to enter $`\textcolor{green}{\text{adb shell}}`$ (not $`\textcolor{red}{\text{non-adb shell}}`$). Move the downloaded gmh apk file to the root of your device internal storage and execute the above provided ADB command. [Video walkthrough](https://youtu.be/uWhj_q_YWDk) 

Note:  Setting up LADB sometimes requires a few attempts to be make it pair successfully. Rebooting the device maybe needed.

Google play protect may prompt warning like [this](https://user-images.githubusercontent.com/65062033/219950016-64e31d3a-952a-4730-90f9-47589141f46a.png) or  [this](https://github.com/tribalfs/GalaxyMaxHzPub/assets/65062033/f0389530-c6db-4ce5-8c30-d81dcbbeb8c9) when installing the app for the first time due to the app's usage of old sdk, you can just ignore it and click ["More details"](https://github.com/tribalfs/GalaxyMaxHzPub/assets/65062033/f0389530-c6db-4ce5-8c30-d81dcbbeb8c9) and  ["Install Anyway"](https://github.com/tribalfs/GalaxyMaxHzPub/assets/65062033/db7daf02-b1f9-4928-8173-dfb34148d533). Please check [FAQ #1](https://github.com/tribalfs/GalaxyMaxHzPub/wiki/Frequently-Asked-Questions-(FAQs)#1-why-is-it-that-we-cant-download-this-app-in-play-store-and-how-do-we-know-its-safe--why-its-a-single-device-license--if-i-cant-pay-using-paypal-are-there-other-payment-options-the-app-also-prompts-this-app-was-built-for-an-older-version-of-android-when-opened-for-first-time) for the related info/explanation and privacy related concern.**

###  After install and or after OS update, you may need to **allow restricted settings**
You may also need to "Allow restricted settings" to the app. You need this if some Galaxy MaxHz settings won't stick and won't work properly.
Open Settings > Apps > Galaxy MaxHz > Click top right menu and Allow restricted settings.
Menu will be hidden once done. If you haven't done it yet but the menu is not shown, go to Settings > Accessibility and turn on > Galaxy MaxHz. It should show a prompt that you have to allow restricted settings first. Then check again if the menu is already shown.
