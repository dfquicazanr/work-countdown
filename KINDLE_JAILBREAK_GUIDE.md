# Kindle 3rd Gen Keyboard Jailbreak Guide (WinterBreak)

This guide provides a comprehensive step-by-step process to jailbreak your Kindle 3rd Generation (Kindle Keyboard) using the WinterBreak method from [kindlemodding.org](https://kindlemodding.org/jailbreaking/WinterBreak/).

## Prerequisites

### What You Need

1. **Kindle 3rd Generation (Kindle Keyboard)**
   - Models: Kindle Keyboard (K3), Kindle Keyboard 3G
   - Firmware: Works on most firmware versions

2. **Required Files**
   - WinterBreak jailbreak package (download from kindlemodding.org)
   - USB cable to connect Kindle to computer

3. **Computer Requirements**
   - Windows, macOS, or Linux computer
   - Ability to extract ZIP files
   - USB port

### Important Warnings

⚠️ **Before You Begin:**
- Jailbreaking may void your warranty
- Back up any important content from your Kindle
- Ensure your Kindle is charged (at least 50% battery recommended)
- Do not disconnect your Kindle during the process
- This guide is for educational purposes only

## Step-by-Step Jailbreak Process

### Step 1: Check Your Kindle Model and Firmware

1. On your Kindle, press the **Home** button
2. Press **Menu** button
3. Select **Settings**
4. Press **Menu** again and select **Device Info**
5. Note your firmware version (e.g., 3.4.2)
6. Verify you have a Kindle Keyboard (3rd Generation)

### Step 2: Download WinterBreak Package

1. Visit [kindlemodding.org/jailbreaking/WinterBreak/](https://kindlemodding.org/jailbreaking/WinterBreak/)
2. Download the WinterBreak jailbreak package
3. Extract the ZIP file to a folder on your computer
4. Inside you should find:
   - `ENABLE_DIAGS` file
   - `runme.sh` script
   - Additional supporting files

### Step 3: Put Kindle in USB Drive Mode

1. Connect your Kindle to your computer using the USB cable
2. Wait for your computer to recognize the Kindle as a USB drive
3. The Kindle screen should show "USB Drive Mode"
4. A new drive/volume should appear on your computer (usually named "Kindle")

### Step 4: Copy WinterBreak Files to Kindle

1. Open the Kindle drive on your computer
2. Copy the **ENABLE_DIAGS** file to the root directory of your Kindle
   - Root directory = the main folder, not inside any subfolder
3. **Safely eject/unmount** the Kindle from your computer
4. Disconnect the USB cable from your Kindle

### Step 5: Trigger Diagnostics Mode

1. On your Kindle, ensure you're at the Home screen
2. Type on the keyboard: `;debugOn` (semicolon followed by debugOn, no spaces)
   - This enables debug mode
3. Press **Enter**
4. Type: `;deetest` (semicolon followed by deetest)
5. Press **Enter**
6. The Kindle should reboot into diagnostics mode
   - You'll see a diagnostics menu with a white/grey screen

### Step 6: Run the Jailbreak Script

**In Diagnostics Mode:**

1. When in the diagnostics menu, use the 5-way controller to navigate
2. Select **"Exit, Reboot or Disable Diags"**
3. Then select **"D) Disable Diags Boot"**
4. Your Kindle will reboot normally
5. After rebooting, the jailbreak installation will begin automatically
6. You may see a progress bar or status messages
7. The Kindle will reboot again once complete

### Step 7: Verify Jailbreak Success

1. After the Kindle finishes rebooting, press the **Home** button
2. Connect your Kindle to your computer via USB again
3. Open the Kindle drive
4. Look for a new folder called **"jailbreak"** or **"launchpad"** in the root directory
   - If this folder exists, the jailbreak was successful!

### Step 8: Install KUAL (Optional but Recommended)

KUAL (Kindle Unified Application Launcher) is a menu system for jailbroken Kindles:

1. Download KUAL from kindlemodding.org
2. Extract the KUAL package
3. Copy the extracted files to your Kindle's root directory via USB
4. Safely eject the Kindle
5. On your Kindle, go to Home
6. You should now see a KUAL icon in your library
7. Click it to access jailbreak applications and extensions

## Troubleshooting

### Kindle Won't Enter Diagnostics Mode

- Make sure you're typing the commands correctly: `;debugOn` and `;deetest`
- The semicolon is important - it's on the keyboard's key with the colon
- Try restarting your Kindle and trying again

### ENABLE_DIAGS File Not Working

- Ensure you copied it to the root directory (not inside any folder)
- Make sure you safely ejected before disconnecting
- The file should not have a .txt extension (check hidden extensions on Windows)

### Jailbreak Didn't Install

- Verify your firmware version is compatible
- Try repeating the process from Step 4
- Make sure your Kindle battery is sufficiently charged

### Kindle Stuck on Diagnostics Screen

- Select "Exit, Reboot or Disable Diags"
- Choose "D) Disable Diags Boot"
- If unresponsive, hold the power slider for 20 seconds to hard reset

## Post-Jailbreak

### What You Can Do Now

Once jailbroken, you can:
- Install custom screensavers
- Install additional fonts
- Add functionality with KUAL extensions
- Install screen rotation helpers
- Add advanced file management tools
- Install Python interpreters and scripts

### Recommended Next Steps

1. **Install KUAL** - Essential menu system for managing jailbreak features
2. **Install MobileRead Package Installer (MRPI)** - Makes installing packages easier
3. **Backup your jailbreak** - Keep copies of important jailbreak files
4. **Explore kindlemodding.org** - Find extensions, screensavers, and tools

### Firmware Updates

⚠️ **Important:** Installing official Amazon firmware updates may remove your jailbreak!

- Check kindlemodding.org before updating firmware
- Some updates can be manually installed while preserving the jailbreak
- Always backup your jailbreak files before any update

## Reverting the Jailbreak

If you want to remove the jailbreak:

1. Perform a factory reset from Settings
2. Or install official Amazon firmware update
3. Note: This will remove all your personal content and jailbreak modifications

## Additional Resources

- **Main Resource:** [kindlemodding.org/jailbreaking/WinterBreak/](https://kindlemodding.org/jailbreaking/WinterBreak/)
- **Community Forum:** MobileRead Forums - Kindle Developer's Corner
- **KUAL Extensions:** [kindlemodding.org/kual-extensions](https://kindlemodding.org)
- **Custom Screensavers:** Various sources in MobileRead forums

## Support and Community

For help and support:
- Visit the MobileRead Forums
- Check kindlemodding.org documentation
- Join Kindle modding communities online

## Legal Disclaimer

This guide is for educational purposes only. Jailbreaking your Kindle:
- May void your warranty
- Should only be done on devices you own
- Is your own responsibility
- May violate terms of service

The authors of this guide are not responsible for any damage to your device.

---

**Last Updated:** February 2026
**Tested On:** Kindle Keyboard (3rd Generation)
**Method:** WinterBreak
