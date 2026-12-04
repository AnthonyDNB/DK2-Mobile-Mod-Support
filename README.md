# DK2 Mobile Mod Support
Enables mod support for the Android mobile version of *Door Kickers 2*. Requires no rooting

## Disclaimer

KHG has stated that they are exploring to add official mod support for the mobile version. Because of this, this workaround will become obsolete and ported mods will properly require changes following future game updates.

## Notes
Most mods will not work out of the box. Compatibility depends on what files the mod modifies:

* **Textures & UI (Requires Porting):** Any mods that adds or alters textures or GUI elements such as custom units or equipment and such, requires its textures and GUI files to be converted and adapted for the mobile version before they will work properly.
* **Data-Driven Mods (Compatible):** Mods that are only XML driven such as translations or custom attack types/binds should work out of the box without any changes.

This is for Android only, It may work on a jailbroken iOS device, though this has not been tested or verified.

By extension adding maps will work fine but trumbnails wont show up properly.

## Quick Start Guide
1. **Download the files:** Download the ZIP archive to your PC.
2. **Close the game:** Ensure *Door Kickers 2* is completely closed on your Android device (not running in the background).
3. **Extract the folder:** Unzip the downloaded archive on your PC to locate the `Data` folder.
4. **Transfer to your device:** Connect your Android device to your PC and copy the `Data` folder into the game's data directory: ```Android/data/com.khg.doorkicker2/```
5. **Launch the game:** Open Door Kickers 2 on your device, the mod button will now appear on the main menu.
6. **Transferring Mods:** Copy any mods you want to transfer to the mods data directory:
``` Android/data/com.khg.doorkicker2/mods ```

## Ported Mods List
**[Project ARES](https://github.com/LARP-Squad/Project-ARES-Mobile)**<br>
**[United States Armed Forces](https://www.nexusmods.com/doorkickers2/mods/398?tab=description)**<br>
**[Nowheraki Ground Forces](https://www.nexusmods.com/doorkickers2/mods/399)**<br>
# For Mod Developers

To port an existing PC mod to the mobile version, you will need to convert your DDS textures to the mobile ASTC format, adapt your GUI XML files (such as Custom Deploys), and change some lines in your Doctrine xml file for it to work properly.

## Converting DDS Textures<br>
Method 1: Built-in Game Converter

1. Install NVIDIA Texture Tools
2. Copy the NVIDIA Texture Tools executable by placing `nvtt_export.exe` into the following folder path inside the game's tools directory: ```
   C:\Program Files (x86)\Steam\steamapps\common\DoorKickers2\tools```
3. Create a new folder and copy DoorKickers2.exe into it.
4. Add your mod textures by creating a data/ folder inside your new directory and placing all the DDS textures you want to convert inside it.
5. Run the conversion command flag by using the command prompt in your new folder and running:
DoorKickers2.exe `-compress_all_dxt_to_astc`

Method 2: Using the DK2 Mobile Texture Converter<br>
https://github.com/parkcheol1004-commits/-DK2-Mobile-Texture-Converter/releases/tag/v0.1.0

## Adapting Custom Deploys & GUI Edits<br>
To make porting custom deploys and UI elements easier, use the **[DK2 Mobile UI Utility Mod](https://github.com/AnthonyDNB/DK2-Mobile-UI)**. It replicates the mobile UI layout directly on PC, allowing you to design, test, and adjust your mod's GUI elements before porting them to mobile.

## Doctrine XML Changes<br>

Replace these lines in your doctrine unit file(s) from this:
```
<OnClick>
   <Action type="PlaySound" target="gui_customize_equip"/>
   <Action type="TriggerEvent" target="GUI_GAME_DOCTRINE_SELECT"/>
</OnClick>
<OnRClickDown>
   <Action type="PlaySound" target="gui_customize_equip"/>
   <Action type="TriggerEvent" target="GUI_GAME_DOCTRINE_REMOVE"/>
</OnRClickDown>
```
To this:
```
<OnCursorDown>
   <Action type="Show" target="Doctrine_Node_Tooltip"/>
</OnCursorDown>`
```
