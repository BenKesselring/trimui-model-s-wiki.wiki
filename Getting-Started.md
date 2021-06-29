# So you just got your system...

Let's go over how to use the stock interface, how to upgrade your unit and how to add/backup titles off the pre-included SD card!

## First Steps/Getting Familiar
In the box, you likely received your system, a USB-C cable and an SD Card (either in a little case or inside your unit itself). Boot your system up and let's get a bit familiar with the stock operating system (we'll be referring to it further as just "Stock OS").

![](http://www.trimui.com/theme/trimui/images/index/main4-01.png)![](http://www.trimui.com/theme/trimui/images/index/main4-02.png)![](http://www.trimui.com/theme/trimui/images/index/main4-03.png)

By default, the Trimui's stock interface is layed out with mutliple sections:
* **Favorite** - where favorited games from across the system's various emulators live
* **Retrogame** - where all emulated systems live (more info on included systems below)
* **Game** - where pre-included Linux games live. Only three are included, despite the website promising more.
* **File** - a basic file browser that will let you see images, launch executables, and update the stock OS or move to a custom launcher.
* **Setting** - applet that will let you change default values such as brightness, volume, background music and UI language. You can even run hardware tests from here!

### Supported Systems
Under **Retrogame**, you will have options for all of the supported systems. Selecting a system will bring you into a list of the titles on your SD card for you to launch. Out of the box, the supported systems are:
* Arcade
* NeoGeo 
* FC (Famicom/Nintendo Entertainment System)
* SFC (Super Famicom/Super Nintendo Entertainment System)
* GB (GameBoy, Gameboy Color)
* GBA (GameBoy Advance)
* MD (MegaDrive/Genesis)
* SMS (Sega MasterSystem/Game Gear)
* PCE (PC Engine/Turbo Grafx 16)
* PS (PlayStation)

On stock OS each system will vary a bit on how playable they are. Everything up to 16 bit (SNES, TG16, Genesis) will run fantastic and look extremely crisp on the Trimui's screen, but systems such as Arcade and PlayStation will have some issues with fancier titles. 
### Playing Games
Selecting each system will bring you into a list of games on your SD card. Selecting a title will launch the emulator and bring you straight into the game. 

In game, you can select the middle MENU button on your system to bring up TrimUI's stock menu system. Here you have options for changing the volume, adjusting brightness, creating save states, and exiting your game. Some systems, such as GameBoy have additional settings for setting the screen aspect ratio.

### Settings
The settings pane has the following options:
* Keys Map
  * Set to `default` normally, but can also be set to `rotate 90` for vertical arcade shooters.
* Language
  * Out of the box, the system will likely come in Chinese if purchased off retailers such as AliExpress or Banggood. Some Amazon sellers or various online shops may change the language before shipping your unit out. 
  * If the system is in Chinese, press RIGHT until you see the icon with a gear. This is the settings app. Press the rightmost/east button (hereon referred to as "A") to bring up a new menu. The first option is for controls. Scroll down once more until you see a little "i" icon. Select it with "A" and then select `001 English` to change the UI into English. Further languages are available in this list, if desired.
* Volume
  * Value out of 20.
* BGM Volume
  * Value out of 20. Can be silenced completely to disable background music entirely.
* Brightness
  * Value out of 10.
* Refresh Roms
* Factory Reset
  * This will clear all settings to the stock UI. **Contents of your SD card will NOT be deleted**
* Device Info
  * This section lists your model (either Trimui Model S or Powkiddy A66), Serial, Firmware Version, CPU frequency, Memory amount and SD card space.
* Hardware Test
  * This applet is useful for testing the keys, display and USB connectivity. **Note** that Stock OS doesn't include any USB functionality, despite the instruction manual saying it does. USB Bridge/ADB connectivity is a feature of both MinUI and GMenuNX respectively. 
  * SD card and Stress tests shouldn't be run at random but more for testing specific issues.

### Screen Tearing
Out of the box, the stock OS exhibits a great deal of screen tearing, visible in many games with horizontal scrolling. It appears that the screen is "cut" or "torn" in half, making part of the image almost split from the rest during motion. This has been remedied a bit with further firmware updates but most significantly with firmware version 0.104. Most units will come with this pre-installed out of the box, but details on upgrading your system will be included in this Wiki. 

Both custom launchers MinUI and GmenuNX have done a great deal on their own to further resolve issues with screen tearing. Recent updates to both have resulted in almost getting rid of the issue entirely! It is therefore STRONGLY recommended switching to either once your system is up-to-date and all backed up. 

## Updating the stock firmware
Many systems shipping now will come pre-loaded with firmware version 0.104. This is one of the more significant update versions as it adds more fixes to screen tearing. Before running ANY updates, either via basic updates or flashing, be sure to BACK UP anything off your SD card that you aren't willing to lose. Using another, smaller SD card might even be a good idea for just updating. **Note** that manually flashing does NOT require you to have your SD card inserted while basic updates DO since you are updating directly off the card.
### Basic Update Process
Smaller updates, such as version 0.105, can be upgraded to by downloading the updates from [here](http://trimui.com/page.php?id=2) and placing the `TrimuiUpdateV*.zip` file onto the root of your SD card.
Navigating in the OS, select **Files** and you should see your `TrimuiUpdateV*.zip` file in the first directory. Select this to initiate the update. 
### Manual Flashing
Now, if your system is on a version _lower_ than 0.104, it is a good idea to **manually** flash the update using Phoenix RecoverySuite. This tool is provided on the Trimui update site linked above. [Here](http://www.trimui.com/download/Trimui_Factory_Recovery_model_S_dark_V0.104_en.zip) is a direct link to 0.104.
* Download the recovery zip above and extract it to whatever folder is convenient.
* Inside the folder you will have `PhoenixSuite.zip`, `how_to_update.doc`, and `trimui_model_S_dark_V0.104_en.img`. Extract `PhoenixSuite.zip` into it's own folder and enter it.
* Plug your TrimUi into your computer via a compatible USB-C to USB-A adapter. It should pop-up as a generic USB (or Android) device.
* Launch the `PhoenixSuite.exe` from inside your PhoenixSuite folder. This will bring up the following window
