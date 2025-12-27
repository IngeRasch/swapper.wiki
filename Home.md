# 01. Installation
## 01.01 Native Foundry VTT
1. Open **Foundry VTT**.
2. Go to the tab: **Add-on Modules**.
3. Click the button **Install Module** → A new window opens.
4. Find the text-box labelled **Manifest URL** at the bottom of this new window.
5. Paste https://github.com/IngeRasch/swapper/releases/latest/download/module.json into the text box and press **Install**.

<img width="692" height="678" alt="Installation" src="https://github.com/user-attachments/assets/8562e666-ee5d-43fd-81c3-30b8783ed0b5" />

Remember to active the module inside Foundry VTT, **Game Settings** → **Manage Modules**.

<img width="739" height="687" alt="Module_Management" src="https://github.com/user-attachments/assets/71230a5b-cb88-4be0-9a42-c132dd4f375d" />


# 02. A quick introduction
## 02.01 How the module works
This module works like this:
1. It monitors tokens.
2. If a token's rotation changes, the token's Image Path is checked.
3. If there is a filename matching the configured rotation, the filename is replaced.

## 02.02 What is this file suffix thing?
Ok, so how does the module know if a filename matches a given rotation?
The module assumed that the filename is structured like this:
something_N.png (i.e. for North), something_S.png (i.e. for South), etc.
The module calls this **Rotation File Suffixes**, since the suffix (everything after the last underscore) represents the rotation.

## 02.03 What is Rotation File Suffixes?
The module relies on a table that tells it which file suffix is closest to the token's current rotation.
This could looks something like this:
0 degrees, _Down
90 degrees, _Left
180 degrees, _Up
270 degrees, _Right

If a token is rotated to 100 degrees, the module will determine that 100 degrees is closer to 90 degrees than to 180 degrees, and try to change the filename from whatever_something.webp to whatever_Left.webp.

## 02.04 Ok... So how to I tell the module which rotations I want it to pick?
There are two ways to set.
Either use a table that holds the global rotation file suffix (what most tokens will use), or use a token specific one (what one single token can use).
The logic here is that you might have a library with many files, that end in _N, _NE, _S, _SW etc. That should be in the global table.
Perhaps you also have a one token from a different image set that ends in _Up, _Down, _Left, _Right. Then these can be set up with a token specific table that overrides the global table.

It's also possible to set it so that there is no image changes on globally, and/or no image changes on a specific token.

The next chapter in this Wiki will go into more depth on how to set this up.

# 03. How to set up and use
## 03.01 Game Settings
### 03.01.01. Enable Global Swapping
Go to **Game Settings** → **Configure Settings**.
Toggle **Global Image Swapping on Rotation** to ON.
Setting this to ON will tell the module to try to swap the image on all token, each time they rotates. If a token does not have multiple images in the same folder, representing the configured rotations in **Global Rotation File Suffixes**, it's advisable to disable image swapping on that token.

<img width="812" height="686" alt="Game_Settings" src="https://github.com/user-attachments/assets/f6d17d79-b554-4774-a487-44a37a315935" />


### 03.01.02. Configure Global Rotation File Suffixes
Also under **Game Settings** → **Configure Settings**, click the button labelled **Rotation File Suffixes**.
A table editor opens where you can:
* Add or remove rows for rotation angles (0–359°).
* Assign a file suffix for each angle.
* Restore default table.

<img width="813" height="686" alt="Game_Settings_Configure_Global_Rotation_File_Suffixes" src="https://github.com/user-attachments/assets/3ca12f7f-14c8-4ffb-9dd2-5acbe08f45c1" />


**Please note that the underscore should not be entered into the table!**

Duplicate rotations in the matrix are not allowed.
Rotations outside 0–359° are normalized automatically.

Example:
* 0° → _north _(If the character rotation is closest to 0, the module will change token_imge_previous to token_image_north)_
* 90° → _east _(If the character rotation is closest to 90, the module will change token_imge_previous to token_image_east)_
* 180° → _south _(If the character rotation is closest to 180, the module will change token_imge_previous to token_image_south)_
* 270° → _west _(If the character rotation is closest to 270, the module will change token_imge_previous to token_image_west)_

This matrix applies to all tokens unless overridden on a specific token, in the **Token Configuration** menu, which is reachable when i.e. right-clicking a token and selecting the gear icon.

## 03.02 Token Configuration
### 03.02.01. Find the Token Specific options
Go to the **Token Configuration** menu, which is reachable when i.e. right-clicking a token and selecting the gear icon.
Go to the **Apperance** tab.
There should now be a box containing options for **Swap Token Image on Rotation**.

<img width="434" height="986" alt="Token_Configuration" src="https://github.com/user-attachments/assets/967ea071-a881-4859-8f4a-4c3e2237ee03" />


### 03.02.02. Override Global Settings
This toggle is used to tell the module to not change images on this token, even if **Enable Global Swapping** is **enabled** in the game settings.
Useful if this specific token does not have images to represent different rotations.

### 03.02.03. Enable Image Swapping on Rotation
This toggle is used to the the module to change images on this token on rotation, even if **Enable Global Swapping** is **not enabled** in the game settings.
Useful if this specific token have images to represent different rotations, but the vast majority of tokens do not.

### 03.02.04. Configure Token Specific Rotation File Suffixes
Click the button labelled **Rotation File Suffixes** to bring up a table editor where you can:
* Add or remove rows for rotation angles (0–359°).
* Assign a file suffix for each angle.
* Restore default table.

<img width="431" height="981" alt="Token_Configuration_Configure_Token_Specific_Rotation_File_Suffixes" src="https://github.com/user-attachments/assets/cc26a8a4-b072-4db4-9a8b-5fad8cc39f35" />


**Please note that the underscore should not be entered into the table!**
Duplicate rotations in the matrix are not allowed.
Rotations outside 0–359° are normalized automatically.

Example:
* 0° → _Down
* 90° → _Left
* 180° → _Up
* 270° → _Right

This matrix applies to only this specific tokens unless **Enable Image Swapping on Rotation** is disabled on this same token.