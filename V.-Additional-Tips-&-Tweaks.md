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

**4** - Enhanced options such as setting region on boot and an in-game menu with cheats can be accessed using the [Neo Geo UNIBIOS](http://unibios.free.fr/download.html). Download the linked archive and extract the `uni-bios.bin` file to your PC. Open up your already (legally) obtained `NEO GEO.zip` without extracting (using a program like 7Zip or WinRAR) and add the `uni-bios.bin` file to the archive. You can set the "system" for GnGeo to "Unibios" by adding a line to the file called `gngeorc` under `/Roms/NEOGEO/.gngeo` for MinUI or `/Apps/GnGeo` for GmenuNX saying `system unibios` 
 
## Managing device via USB

## Changing the boot logo

## Skinning the stock UI

## Powkiddy/TrimUI stickers and emblems

## Compatible cases

