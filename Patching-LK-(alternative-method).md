1. Go back to the [MTK Client](https://github.com/bkerler/mtkclient/archive/refs/heads/main.zip) folder
2. Open the console again in `MTK Client` folder
   <p align="center"><img src="https://i.imgur.com/RJtobaI.png"></p>
3. Make sure your phone is powered off, hold down both **Vol+, Vol-** and connect the usb cable.
4. Run `python mtk r lk lk.bin`. There will now be a `lk.bin` file in **MTK Client** folder.
	<p align="center"><img src="https://i.imgur.com/gL4Qpc2.png" height=500 ></p>
5. Ensure you have pip installed. Run `pip3 install --upgrade git+https://github.com/R0rt1z2/lkpatcher` to install lkpatcher
6. In a terminal in the folder where lk.bin is located, run `python -m lkpatcher lk.bin -o patched.bin`. A `patched.bin` file will be created. Move it to **MTK Client** folder. **❗ If you get errors, use command `python mtk r lk2 lk.bin` in *step 4***
	<p align="center"><img src="https://i.ibb.co/9rc1cKF/Untitled.jpg" alt="Untitled" height=700 ></p>
8. Run command `python mtk w lk lk-patched.bin`