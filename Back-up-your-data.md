# This method makes a backup of entire partitions in case you brick the device or want to restore stock firmware.

>[!WARNING]
> ### ❗ PERSONAL DATA IS NOT BACKED UP USING THIS METHOD. 
> ### Use GDrive, another cloud service, or transfer your personal data to a physical media, wherever you feel it is safe.

* * *
> [!IMPORTANT]
> ## If you have installed OrangeFox recovery already you may follow [Method 2](#method-2-ofox-only)
* * *

> [!TIP]
> # Method 1

## Prerequisites
- [USB2SER](https://drive.google.com/file/d/1_SWiU9Ip9-sf8D-7VVIxcfXUpjsKlAdz/view?usp=drive_link)
- [USBDk](https://github.com/daynix/UsbDk/releases/download/v1.00-22/UsbDk_1.0.22_x64.msi)
- [Python from Microsoft Store](https://apps.microsoft.com/store/detail/python-310/9PJPW5LDXLZ5)
- [MTK Client archive](https://github.com/bkerler/mtkclient/archive/refs/heads/main.zip)

1. Install python, USB2SER (find the `cdc-acm.inf` file, right click and press `Install`) and USBdk

2. Run `pip3 install -r requirements.txt` in a cmd in `MTK Client's folder to install all required dependencies. Prepare a folder in which to store backed up partitions.

3. Turn your phone off, hold volume buttons, run this command `python mtk rl --skip userdata "<full path to store the backup files>" ` and connect your phone to your computer (Replace `<full path to store the backup files>` with the path of the folder you made in Step 2). If you want to back up specific partitions, use this command `python mtk r partition-name partition-name.img` (replace `partition-name` with the partition you want to back up. For example, for `boot` it would be `python mtk r boot boot.img`)

![](https://i.imgur.com/wBPSBxg.png)

##### This is what will show while the backup is running:

![](https://i.imgur.com/PTG4sik.png)

4. After the command finishes, check the folder to make sure the backup was made to the correct location and that there are *51 files*

![](https://i.imgur.com/HL49pJa.png)

## To flash the entire backup back to your device use `python mtk wl (folder name)` in a command prompt. To only flash some files use `python mtk w (partition) (file name)`.

>[!CAUTION]
> ## ❗ A preloader file will be backed up inside `mtk client` folder. Keep that file as safe as possible, as it's crucial to restoring the firmware.
> ## ❗ DO NOT FLASH SOMEONE ELSE'S FIRMWARE FILES (EXCEPT ONES SPECIFICALLY PROVIDED FOR THAT PURPOSE AND FOR THESE EXCLUDE `cdt_engineering` AND `opporeserve2`)

> [!TIP]
> # Method 2 (OFOX ONLY)

## Prereq
- Ofox recovery
- Backup zip: [Mega.nz](https://mega.nz/file/6kEE3Iia#AL5wKPioDe_kBS3m4WyBzNmClbE8rD0hNHO6jyoFzXw) | [Google Drive](https://drive.google.com/uc?id=1wTrXa53Xh-AoKKkjhBgBTx5P7KO7dLDy&export=download)

1. Download the zip file to your phone
2. Reboot to recovery with `adb reboot recovery`
3. Search for the zip and start flashing. It will back important partitions to a `partition-backup.zip` file in your Internal Storage (and SDCard if you have one inserted).
4. If you do **not** have an SDCard installed, you may connect your phone to your computer and download the `partition-backup.zip` file to your computer as well.

### To restore this backup, flash the `partition-backup.zip` file to your phone.