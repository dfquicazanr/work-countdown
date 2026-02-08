# Kindle 3rd Generation Keyboard - WinterBreak Jailbreak Guide

This guide provides step-by-step instructions for jailbreaking your Kindle 3rd Generation (Keyboard model) using the **WinterBreak** method from [kindlemodding.org](https://kindlemodding.org/jailbreaking/WinterBreak/).

## Table of Contents
- [Prerequisites](#prerequisites)
- [Important Warnings](#important-warnings)
- [Step-by-Step Instructions](#step-by-step-instructions)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)

## Prerequisites

Before you begin, ensure you have the following:

1. **Kindle 3rd Generation (Keyboard)** - This includes:
   - Kindle Keyboard 3G (Free 3G + WiFi)
   - Kindle Keyboard WiFi
   - Serial number starting with B006, B008, B00A, or similar K3 serial prefixes

2. **USB Cable** - To connect your Kindle to your computer

3. **Computer** - Windows, Mac, or Linux

4. **WinterBreak Jailbreak Files** - Download from [kindlemodding.org/jailbreaking/WinterBreak/](https://kindlemodding.org/jailbreaking/WinterBreak/)

5. **Firmware Compatibility** - Check your current firmware version:
   - Go to: `Home → Menu → Settings → Menu → Device Info`
   - WinterBreak works on firmware versions up to 3.4.3

## Important Warnings

⚠️ **READ BEFORE PROCEEDING:**

- Jailbreaking voids your warranty
- Always backup your Kindle documents before proceeding
- Do not disconnect your Kindle during the process
- Ensure your Kindle has at least 50% battery charge
- Follow the steps exactly as described
- This process is at your own risk

## Step-by-Step Instructions

### Step 1: Check Your Firmware Version

1. On your Kindle, press the **Home** button
2. Press **Menu** button
3. Select **Settings**
4. Press **Menu** button again
5. Select **Device Info**
6. Note your firmware version (e.g., "Kindle 3.4.3")

**Important:** If your firmware is higher than 3.4.3, you may need to use an alternative jailbreak method.

### Step 2: Download WinterBreak Files

1. Visit [https://kindlemodding.org/jailbreaking/WinterBreak/](https://kindlemodding.org/jailbreaking/WinterBreak/)
2. Download the appropriate WinterBreak package for Kindle 3 (Keyboard)
3. Extract the downloaded ZIP file to a folder on your computer
4. You should see files including:
   - `jailbreak.sh` or similar script files
   - `WinterBreak` exploit files
   - Installation instructions

### Step 3: Prepare Your Kindle

1. Connect your Kindle to your computer via USB cable
2. Your Kindle should appear as a removable drive named "Kindle"
3. Open the Kindle drive in your file explorer
4. **Backup your documents:** Copy the `documents` folder to your computer as a backup

### Step 4: Copy WinterBreak Files to Kindle

1. Copy the WinterBreak jailbreak files from your extracted folder to the **root directory** of your Kindle (not inside any folders)
2. The root directory is the main "Kindle" drive, at the same level as the "documents" folder
3. Files to copy typically include:
   - `update_jailbreak_*.bin` or similar update file
   - Any other files specified in the WinterBreak package

### Step 5: Safely Eject Your Kindle

1. **Safely eject** the Kindle drive from your computer (very important!)
   - **Windows:** Right-click on the Kindle drive → "Eject"
   - **Mac:** Drag the Kindle icon to Trash or use the eject button
   - **Linux:** Use `umount` command or file manager eject option
2. Your Kindle should return to its normal display
3. **DO NOT** disconnect the USB cable yet

### Step 6: Install the Jailbreak

1. On your Kindle, press the **Home** button
2. Press the **Menu** button
3. Select **Settings**
4. Press the **Menu** button again
5. Select **Update Your Kindle**
6. Confirm the update when prompted

**What happens next:**
- Your Kindle will restart
- You'll see the update progress bar
- The Kindle will reboot (this may take 2-5 minutes)
- DO NOT interrupt this process

### Step 7: Wait for Completion

1. The Kindle will automatically restart
2. Wait for the home screen to appear
3. The entire process typically takes 2-5 minutes
4. If the Kindle seems frozen for more than 10 minutes, see [Troubleshooting](#troubleshooting)

### Step 8: Disconnect and Clean Up

1. Once your Kindle has fully restarted and shows the home screen
2. Connect your Kindle to your computer again via USB
3. Open the Kindle drive
4. **Delete the jailbreak files** you copied earlier (the `update_*.bin` files)
5. Safely eject your Kindle
6. Disconnect the USB cable

## Verification

To verify that your jailbreak was successful:

1. Connect your Kindle to your computer via USB
2. Open the Kindle drive
3. Look for new folders or files that weren't there before, such as:
   - `mrpackages` folder
   - `extensions` folder
   - `jailbreak` related files

**Alternative verification:**
- If you see a semicolon (`;`) when you type on the Kindle keyboard (Search box), the jailbreak may have worked
- The presence of the ability to install custom packages confirms success

## Troubleshooting

### Kindle Won't Update or Says "Unable to Update"

- Ensure you downloaded the correct WinterBreak package for Kindle 3
- Verify the update file is in the root directory (not in documents or other folders)
- Try restarting your Kindle and attempting the update again
- Check that your firmware version is compatible

### Kindle Freezes During Update

- Wait at least 15-20 minutes before taking action
- If still frozen after 20 minutes, hold the power slider for 20 seconds to force restart
- If the jailbreak didn't complete, you may need to try again

### Update File Not Found

- Ensure the file is named correctly (don't rename it)
- Make sure the file is in the root directory of the Kindle
- Verify you safely ejected before trying to update

### Wrong Device Error

- Confirm you have a Kindle 3rd Generation (Keyboard model)
- Check your serial number (Settings → Device Info)
- Ensure you downloaded the Kindle 3 version of WinterBreak, not other models

## Next Steps

After successfully jailbreaking your Kindle 3rd Generation:

1. **Install KUAL (Kindle Unified Application Launcher)**
   - Visit [kindlemodding.org](https://kindlemodding.org/) for KUAL
   - This provides a menu system for launching applications

2. **Install MRPI (MobileRead Package Installer)**
   - Allows you to easily install packages and extensions
   - Available from MobileRead forums

3. **Explore Custom Screensavers**
   - Install custom screensaver packages
   - Add your own images as screensavers

4. **Custom Fonts**
   - Install additional font packages
   - Customize your reading experience

5. **Other Modifications**
   - USB networking
   - SSH access
   - Custom dictionaries
   - Python applications

## Resources

- **KindleModding.org:** [https://kindlemodding.org/](https://kindlemodding.org/)
- **MobileRead Kindle Forums:** [https://www.mobileread.com/forums/forumdisplay.php?f=150](https://www.mobileread.com/forums/forumdisplay.php?f=150)
- **WinterBreak Method:** [https://kindlemodding.org/jailbreaking/WinterBreak/](https://kindlemodding.org/jailbreaking/WinterBreak/)

## Credits

- WinterBreak exploit developed by the Kindle modding community
- Guide based on information from kindlemodding.org and MobileRead forums

## Disclaimer

This guide is provided for educational purposes. Jailbreaking your Kindle voids its warranty and may violate terms of service. Proceed at your own risk. The authors of this guide are not responsible for any damage to your device.

---

**Last Updated:** February 8, 2026
