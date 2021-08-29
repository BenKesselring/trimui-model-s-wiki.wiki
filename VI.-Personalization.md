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
