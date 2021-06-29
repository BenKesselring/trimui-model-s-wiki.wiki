## Updating the stock firmware
Many systems shipping now will come pre-loaded with firmware version 0.104. This is one of the more significant update versions as it adds more fixes to screen tearing. Before running ANY updates, either via basic updates or flashing, be sure to BACK UP anything off your SD card that you aren't willing to lose. Using another, smaller SD card might even be a good idea for just updating. **Note** that manually flashing does NOT require you to have your SD card inserted while basic updates DO since you are updating directly off the card.
### Basic Update Process
Smaller updates, such as version 0.105, can be upgraded to by downloading the updates from [here](http://trimui.com/page.php?id=2) and placing the `TrimuiUpdateV*.zip` file onto the root of your SD card.
Navigating in the OS, select **Files** and you should see your `TrimuiUpdateV*.zip` file in the first directory. Select this to initiate the update. 
### Manual Flashing
Now, if your system is on a version _lower_ than 0.104, it is a good idea to **manually** flash the update using Phoenix RecoverySuite. This tool is provided on the Trimui update site linked above. [Here](http://www.trimui.com/download/Trimui_Factory_Recovery_model_S_dark_V0.104_en.zip) is a direct link to 0.104.
* Download the recovery zip above and extract it to whatever folder is convenient.
* Inside the folder you will have `PhoenixSuite.zip`, `how_to_update.doc`, and `trimui_model_S_dark_V0.104_en.img`. Extract `PhoenixSuite.zip` into it's own folder and enter it.
* Turn off your system and remove your SD card. Plug your TrimUi into your computer via a compatible USB-C to USB-A adapter. It should pop-up as a generic USB (or Android) device.
* Launch the `PhoenixSuite.exe` from inside your PhoenixSuite folder. This will bring up the following window
<img src="https://github.com/tiduscrying/trimui-model-s-wiki/blob/main/flashing/Snipaste_2021-06-29_14-23-53.png?raw=true" width="450">

* Select the "Firmware" tab
<img src="https://github.com/tiduscrying/trimui-model-s-wiki/blob/main/flashing/Snipaste_2021-06-29_14-24-16.png?raw=true" width="450">
