Welcome to the ROSberryPi wiki!
### 從GitHub開始一個新的repository作法
* 在ROSberryPi資料夾裡執行下列指令

`echo "# ROSberryPi" >> README.md`

`git init`

`git add README.md`

`git commit -m "first commit"`

`git remote add origin https://github.com/josephchen5/ROSberryPi.git`

`git push -u origin master`

http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi

影像檔
https://downloads.ubiquityrobotics.com/pi.html

## 使用 df 查看硬碟狀況，判斷 MicroSD 卡的磁碟編號：
* `df -h`
* `sudo fdisk -l`
* 例如：/dev/sdb

In Linux, you can use a tool called dd (Disk Dump); the following command helps you install OS images to an SD card:
* `sudo apt-get install pv`
The pv tool can help you monitor the progress of this operation:
* `dd bs=4M if=image_name.img | pv | sudo dd of=/dev/sdb`