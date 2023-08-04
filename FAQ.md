# FAQ (Frequently Asked Questions)

### 1. Why is there no progress when using SPFlash Tool?
- If you click download, but there is no progress, go to `Options > Option > Connection` and try another COM port. If still no progress, go back to `Options > Option > General` and untick `Storage Life Cycle Check`.

### 2. Why am I seeing `dm-verity corruption / This device is corrupt and cannot be trusted` when booting up?
- It's completely normal and might be patched in the future. **Press power button to continue**

### 3. Why am I seeing a `Orange State` warning?
- That warning is there because you have successfully unlocked the bootloader. 
- If you want to hide it, download [MTK_Orange_State_Disabler.zip](https://drive.google.com/file/d/1XhUNtCESYWUjcka0DMCq1DAAcmLtc8f3/view?usp=sharing).
- Select `Apply update from ADB` in recovery and on a computer, put the zip file in adb folder and run `adb sideload MTK_Orange_State_Disabler.zip`. 

### 4. I patched my lk, but the phone still says `fastboot_verify_fail`
- Use local method 
**AND / OR**
- Use command `python mtk r lk2 lk.bin` in *step 4*

### 5. I can't reboot to fastboot using `adb reboot bootloader`.
- Try to access fastboot by turning the phone off and holding **Power and Volume Down** 

### 6. I got a `Signature Verification error` in recovery mode. What do I do?
- Tap `Yes` to continue anyway, this goes the same to any other ZIPs you flash.