# Root Android without downloading the boot image

## Why this exists

The standard way to root an Android phone with Magisk is to download the official firmware package for your exact device and build, pull `boot.img` out of it, patch it and flash it back.

For my device that firmware package simply **wasn't available**: no official download and no trustworthy mirror. So instead of hunting for random images online, I extracted the boot image **directly from the phone's own boot partition**, patched it with Magisk and flashed it back. This guide documents that method. It was put together by hand, before AI tooling was around to help.

The same approach is useful for mobile security work: a rooted test device is the foundation for testing mobile apps (traffic interception, certificate pinning analysis, on-device storage review).

## Disclaimer Alert

All the actions described in this repository are your sole responsibility. This can brick your phone and leave it in an irreversible state (fcking dead).

I am not responsible if you brick your phone.

- **Unlocking the bootloader wipes all data on the phone.** Back up first.
- Unlocking may void your warranty, and some banking/payment apps may stop working on a rooted device.
- Every command below must match **your** device. When in doubt, stop.

## Requirements

**Hardware**
- PC (Windows, Linux or macOS)
- Original or known-good USB data cable
- A phone whose bootloader **can** be unlocked (some carrier and vendor models can't be)

**Software** (download from the official sources, not from random mirrors)
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (`adb`, `fastboot`)
- [Magisk](https://github.com/topjohnwu/Magisk/releases) (official GitHub releases only)
- [TWRP](https://twrp.me/Devices/) **built for your exact device model**

> ⚠️ Using a TWRP image built for a different device is the most common way to brick a phone. If there is no TWRP for your model, this method won't work as written.

> On Linux/macOS run the commands from a terminal in the platform-tools folder (prefix with `./` if they aren't on your `PATH`). On Windows use `cmd` or PowerShell.

## Steps

### 1. Prepare the phone

1. Enable Developer options: `Settings → About phone → Build number`. Tap it until you see *"You are now a developer"*.
2. In `Settings → System → Developer options` enable **OEM unlocking** and **USB debugging**.
3. Connect the phone to the PC and accept the USB debugging prompt on the phone. Check the connection with:

   ```bash
   adb devices
   ```

### 2. Unlock the bootloader

> ⚠️ This step wipes all data on the phone.

4. Reboot into the bootloader (fastboot mode):

   ```bash
   adb reboot bootloader
   ```

5. Unlock the bootloader and confirm on the phone's screen:

   ```bash
   fastboot flashing unlock
   ```

   Some older devices use `fastboot oem unlock` instead.

6. Reboot and set the phone up again. Re-enable USB debugging (step 2) and let any system and app updates finish.

   ```bash
   fastboot reboot
   ```

### 3. Boot TWRP temporarily

7. Reboot into the bootloader again:

   ```bash
   adb reboot bootloader
   ```

8. Find out which slot is active (A/B devices). You'll need this in step 11:

   ```bash
   fastboot getvar current-slot
   ```

   If this returns an error or nothing, your device probably isn't A/B and has a single `boot` partition.

9. **Boot** TWRP without flashing it. Nothing is written to the phone:

   ```bash
   fastboot boot twrp.img
   ```

   > Older, non-A/B devices that refuse `fastboot boot` can flash it to the recovery partition instead with `fastboot flash recovery twrp.img` and then use `fastboot reboot recovery`. Only do this if the temporary boot doesn't work.

### 4. Find and extract the boot partition

10. In TWRP go to `Advanced → Copy Log` (called *Capture Log* in some versions), enable **Include Kernel Log** and swipe to confirm. TWRP saves the log to internal storage as `/sdcard/recovery.log` (`recovery.txt` in some versions). Copy it to the PC (enable MTP in TWRP if needed) or pull it:

    ```bash
    adb pull /sdcard/recovery.log
    ```

11. Open the log and search for `boot`. You'll find something like this:

    ```text
    /boot | /dev/block/bootdevice/by-name/boot_a | Size: 96MB
       Flags: Can_Be_Backed_Up IsPresent Can_Flash_Img SlotSelect
       Primary_Block_Device: /dev/block/bootdevice/by-name/boot
       ...
       Backup_Method: dd
    ```

    `/dev/block/bootdevice/by-name/boot_a` is the boot partition **for slot A**. If step 8 reported slot `b`, use `boot_b` instead. Patching the image from the wrong slot will boot-loop the phone. On other phones the path may differ, so always use what your own log shows.

12. **While still in TWRP** (TWRP's shell runs as root), dump the partition to a file:

    ```bash
    adb shell
    # inside the phone's shell (replace the path with the one from your log):
    dd if=/dev/block/bootdevice/by-name/boot_a of=/sdcard/boot.img
    exit
    ```

13. Copy the original image to the PC as a backup. **Keep it.** It's your way back if anything goes wrong.

    ```bash
    adb pull /sdcard/boot.img boot-original.img
    ```

### 5. Patch the image with Magisk

14. Reboot into Android:

    ```bash
    adb reboot
    ```

15. Install the Magisk app:

    ```bash
    adb install Magisk-vXX.X.apk
    ```

16. Open **Magisk**, tap **Install** next to *Magisk*, choose **Select and Patch a File** and pick `/sdcard/boot.img`.
17. Magisk saves the result as `Download/magisk_patched-XXXXX.img`. Copy it to the PC and rename it to `boot-rooted.img`:

    ```bash
    adb pull /sdcard/Download/magisk_patched-XXXXX.img boot-rooted.img
    ```

### 6. Flash the patched image

18. Reboot into the bootloader:

    ```bash
    adb reboot bootloader
    ```

19. Flash the patched image. On A/B devices this writes to the currently active slot:

    ```bash
    fastboot flash boot boot-rooted.img
    ```

20. Reboot:

    ```bash
    fastboot reboot
    ```

21. Open Magisk and check that it shows an installed version. Root is active.

22. Enjoy ;)

## Something went wrong?

If the phone boot-loops after step 19, get back into fastboot (usually by holding **Power + Volume Down**) and restore the original image you saved in step 13:

```bash
fastboot flash boot boot-original.img
fastboot reboot
```
