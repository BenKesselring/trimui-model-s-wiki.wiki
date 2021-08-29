## Emulation Enhancements
### BIOS Files
Most SD cards that are shipped with the device will come with bios files pre-installed (which is somewhat _naughty_). Using GmenuNX or MinUI does not change the fact that you will need BIOS files for specific emulators (PSX, Neo Geo, etc.). 

System | BIOS name | Location (MinUI) | Location (GmenuNX)
-------|-----------|------------------|-------------------
**PlayStation**<sup>1</sup> | `psxonpsp660.bin`, `scph101.bin`, `scph7001.bin`, `scph5501.bin`, `scph1001.bin` | `/Emus/PlayStation.pak/bios` | `/Apps/pcsx/bios`
**GameBoy Advance**<sup>2</sup> | `gba_bios.bin` | `/Emus/GameBoy Advance.pak/` or `/Roms/GameBoy Advance/.picogpsp` | `/Apps/picogpsp/`
**GameBoy Color**<sup>3</sup> | `gbc_bios.bin` | `/Roms/GameBoy/.gambatte/bios` | `Apps/gambatte/bios`
**Sega Mega CD** | `bios_CD_E.bin`, `bios_CD_J.bin`, `bios_CD_U.bin` | `/Roms/Genesis/.picodrive` | `/Apps/picodrive/`
**PC Engine CD** | `syscard3.pce` | `/Roms/TurboGrafx-16/.temper/syscards` | `/Apps/temper/syscards`
**NEO GEO**<sup>4</sup> | `NEOGEO.zip` | `/Roms/NEOGEO/` | `/Apps/gngeo/` or `/Roms/NEOGEO/`

**1** - `psxonpsp660.bin` _personally_ recommended due to its enhanced compatibility made post-release of the PSX specifically for the PSP and PS3's PS1 emulation. I have yet to have a game that's problems aren't fixed somewhat by using this instead of the normal `scph` BIOS files.

**2** - Likely not needed on MinUI for multiple reasons. One being that the stock BIOS file is still in it's original location on the internal storage of your device and two being that picogpsp can also use a emulated BIOS. Some games that are prone to having issues such as Final Fantasy 6 may benefit from having an actual `gba_bios.bin` file placed in the right spot on the SD card.

**3** - _Definitely_ not necessary, but if you want GameBoy Color boot logos, you can put this on the SD card for them. More a cosmetic thing than a practical one as it seems Gambatte is able to handle pretty much everything with the internal emulated BIOS. 

**4** - Enhanced options such as setting region on boot and an in-game menu with cheats can be accessed using the [Neo Geo UNIBIOS](http://unibios.free.fr/download.html). Download the linked archive and extract the `uni-bios.rom` file to your PC. Open up your already (legally) obtained `NEOGEO.zip` without extracting (using a program like 7Zip or WinRAR) and add the `uni-bios.rom` file to the archive. You can set the "system" for GnGeo to "Unibios" by adding a line to the file called `gngeorc` under `/Roms/NEOGEO/.gngeo` for MinUI or `/Apps/GnGeo` for GmenuNX saying `system unibios` If you are missing the `gngeorc` file you can either create an empty text file yourself or download a pre-made one from [here](https://github.com/tiduscrying/trimui-model-s-wiki/raw/main/gngeo/gngeorc).
### GameBoy/GameBoy Color Enhancements (colorization/borders)
MinUI and GmenuNX use the same emulator for GB/GBC called "Gambatte". This emulator allows you to do a few things to customize the look of games. Normal GameBoy games can be colorized or use a different palette than the default pea-green that represents the original GameBoy. Both GameBoy and GameBoy Color games can use borders as well to fill in the sides of the screen that aren't used when using any scaling option other than full-screen. 

Some borders and palettes can be downloaded from [this](https://github.com/SerjTargarien/gambatte-resources) excellent repo by SerjTargarien. Using the both is as simple as putting the folders in the right place -- `/Roms/GameBoy/.gambatte` for MinUI and `/Apps/gambatte` for GmenuNX. You can select both borders and palettes by going into the emulator options (advanced options on MinUI). 

### PicoArch (RetroArch for MinUI & GmenuNX)
Thanks to some incredible work from neonloop, a handful of RetroArch cores have been ported to the Trimui! The cores are still a bit of a work in progress, but represent some awesome potential for future systems to show up on the handheld. From neonloop: 
- Runs libretro cores on TRIMUI. Supports:
  - Arcade (mame2000)
  - Game Boy (gambatte)
  - Game Boy Advance (gpsp)
  - NES (fceumm)
  - Super NES (snes9x2002/snes9x2005)
  - PCE / TurboGrafx-16 (beetle-pce-fast)
  - PlayStation (pcsx_rearmed)
  - more to come
- All emus have fast-forward, soft scaling options, menu+button combo keybindings, per-game config, screenshot, most emus have auto-frameskip based on audio buffer

Zip contains MinUI paks and gmenunx shortcuts for each emu. It will overwrite existing emus in MinUI (except "Super Nintendo (2005)", which needs separate ROM dir), so best to back up or copy only `Games/picoarch.pak` if you want to keep old ones around. In gmenu, will go into separate libretro section. Some don't have icons yet, but you can copy and rename existing icons to match new names. **Grab the latest version from neonloop's git [here](https://files.crowdedwood.com/picoarch.zip).**

### Custom GnGeo Skin
Hebinotsubo created a custom dark skin for GnGeo that can be installed by placing it under the `/Emus/NEOGEO.pak` for MinUI or `/Apps/GnGeo` for GmenuNX
Screenshot of how it's supposed to look below

![](https://github.com/tiduscrying/trimui-model-s-wiki/blob/main/gngeo/screenshot00.jpg?raw=true)
 
## Managing device via USB
Both MinUI and GmenuNX give you options for connecting to your TrimUI via ADB (Android Debug Bridge). You can issue commands, upload files over USB and manage the contents of your SD card (and NAND, so be careful!) using `adb` via your Terminal/Command line _or_ through something like the _very convenient_ [WebADB](https://app.webadb.com/#/). It's worth noting that you may need the ADB driver for your device if it is not already installed. You can install this on Windows  by going into Device Manager.
### Enable ADB through MinUI
1. With your TrimUI connected to your PC via USB, turn on your system and navigate to "Tools".
2. Under tools, you will have an entry titled "USB Bridge". Select it.
3. You should be greeted with a menu saying "Bridge is not running". Press "A" to start the USB bridge.
4. We'll be using WebADB for this example. Open WebADB and locate "Available Devices" on the left-hand side of the screen.
5. Your device should populate here. Select it and then click "Connect" to... connect.
6. From here you should be able to select other options and browse the files of your device. Note that issuing other ADB commands won't work, but traditional Linux commands _can_ be issued via the Terminal Emulator option.

### Enable ADB through GmenuNX
1. With your TrimUI connected to your PC via USB, turn on the system and navigate to "Apps".
2. Under Apps, you will have an option called "ADB". Select it.
3. This will automatically open the connection to receive ADB commands and kick you back to the main menu. This is normal.
4. We'll be using WebADB for this example. Open WebADB and locate "Available Devices" on the left-hand side of the screen.
5. Your device should populate here. Select it and then click "Connect" to... connect.
6. From here you should be able to select other options and browse the files of your device. Note that issuing other ADB commands won't work, but traditional Linux commands _can_ be issued via the Terminal Emulator option. 

![](https://github.com/tiduscrying/trimui-model-s-wiki/blob/main/WebADB/Snipaste_2021-07-29_22-00-47.png)

## Changing the boot logo
Thanks to a script created by [Eggs](https://www.dropbox.com/s/6pd0du3kjkda5jv/bootlogo_changer.zip) and images made by Japanese blog "[hebinotsubo](https://drive.google.com/uc?id=1NsXr6-W7O77KFdpiOntiQVJubtavmbQ6)" and Discord user jdewitz, we can change the screen that is displayed when first turning on your TrimUI with a handy-dandy script. By default, you would have to download the images all independently and then rename the script provided by eggs to match the image you want to set as your boot-logo. I streamlined the process and just made scripts for each image and put them in an archive [here](https://github.com/tiduscrying/trimui-model-s-wiki/blob/main/boot-logos/bootlogos.zip). If you want to create your own logo, the image file has to be in `*.bmp` format and cannot exceed 512KB.

1. Download the archive linked above and extract it to your SD card. You should have a folder titled "boot-logos".
2. Eject your SD card and insert it into your TrimUI. 
3. Using either MinUI or GmenuNX, navigate to the "Commander" application and launch it.
4. From within commander, navigate to wherever you extracted your "boot-logos" folder. Enter it.
5. Based on which image you want to set as your boot logo, select the `.sh` file that matches it and then select "execute". This will apply the image and exit you back to your launcher without any indication it went through -- that's normal.
6. Reboot your system and enjoy your new logo! 

![](https://github.com/tiduscrying/trimui-model-s-wiki/blob/main/boot-logos/bootlogos.png)

## Skinning the stock UI
Once again with the help from Hebinotsubo, the default stock UI can be skinned to have graphics based on your unit with either PowKiddy or TrimUI branding. These zips are available to be flashed as a normal OS update and should ONLY change the branding for the default theme and nothing else. Note that you MUST be on firmware version 0.105!

* [`TrimuiUpdate_NoLogoSkinA66.zip`](https://github.com/tiduscrying/trimui-model-s-wiki/raw/main/stockui/TrimuiUpdate_NoLogoSkinA66.zip) = Removes all branding from the stock UI
* [`TrimuiUpdate_PowKiddySkinA66.zip`](https://github.com/tiduscrying/trimui-model-s-wiki/raw/main/stockui/TrimuiUpdate_PowKiddySkinA66.zip) = Changes all branding to PowKiddy
* [`TrimuiUpdate_TrimuiSkin.zip`](https://github.com/tiduscrying/trimui-model-s-wiki/raw/main/stockui/TrimuiUpdate_TrimuiSkin.zip) = Changes all branding to Trimui

## Using Headphones via USB-C

## Compatible cases

