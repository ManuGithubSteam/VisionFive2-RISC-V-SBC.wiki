This is the easier method:

Download from: https://github.com/starfive-tech/VisionFive2/releases/

Note: the sdcard.img is not a full image with GUI it is just used to easily patch the firmware.

To boot from the SD Card you have to have the SPI levers in the right way see here. Look for TF Card: https://www.waveshare.com/product/risc-v/boards-kits/visionfive2/visionfive2.htm Look for board boot options.

I will try to describe this:

Write the image sdcard.img onto the sdcard. You can use balea etcher for this.

Plug in the ethernet cable on the “middle” ethernet port. The one on the edge does not give you a DHCP adress.

Monitor your router so see what new IP adress gets handet out.

Turn on the VF2 now the Router should assign a new IP adress to your VF2.

Open a Terminal on linux or Download Putty.exe on Windows.

Connect to the risc v with the user root and the password starfive and the ip you read from your router.

Now you should be connected to the VF2 and be logged in now you can flash the firmware and after that shutdown the sdcard.img

Flash firmware. See here for a video:
Updating the VisionFive 2 Firmware (Read video description!) - YouTube 1
With forum post: VisionFive 2 Debian Image(December) Released - #43 by LivingLinux
Or here for text instructions (Can be translated with google): Starfive VisonFive2（RISC-V SBC） で遊ぶ – その2 ファームウェアの書き換え | ず＠沖縄

After the successful firmware flash, flash the debian69 image onto the SDcard and boot it up.

you should have hdmi output.