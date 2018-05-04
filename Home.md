Welcome to the ROSberryPi wiki!
### 從GitHub開始一個新的repository作法
* 在ROSberryPi資料夾裡執行下列指令

`echo "# ROSberryPi" >> README.md`

`git init`

`git add README.md`

`git commit -m "first commit"`

`git remote add origin https://github.com/josephchen5/ROSberryPi.git`

`git push -u origin master`

* `git config --global user.name "XXXXXX"`
* `git config --global user.email "XXXX@XXXX"`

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
## image_backup_commands：
[參考](https://github.com/Hypha-ROS/hypharos_racecar/blob/ver.1-release/document/commands/image_backup_commands)
* `sudo fdisk -l /dev/sdb`
* `sudo dd if=/dev/sdb bs=512 count=29624319 of=~/HyphaROS_xu4_kinetic_20170601-2.img`
* `sudo dd if=/dev/sdb bs=512 count=29624319 | gzip > ~/pi3_ROS_kinetic_20180425.img.gz`

## pi3 安裝 ubuntu 16.04：
* 影像檔 https://ubuntu-mate.org/raspberry-pi/
* 硬體設定 `sudo raspi-config`
* 使用相機 `raspistill -o image.jpg`
## 出現 Software Updater not enough free disk space on disk /boot問題
* 解決方法 參考 https://www.youtube.com/watch?v=oYAnmjT8P-E
![1](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.32.28.png)
![2](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.40.45.png)
![3](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.41.11.png)
![4](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.43.20.png)
![5](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.43.29.png)
![6](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.43.39.png)
![7](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.43.48.png)
![8](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.45.36.png)
![9](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.45.42.png)
![10](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.47.10.png)
![11](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.47.21.png)
![12](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.47.24.png)
![13](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.47.43.png)
![14](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.49.58.png)
![15](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.50.06.png)
![16](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.50.53.png)
![17](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.51.12.png)
![18](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.51.19.png)
![19](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.51.45.png)
![20](https://github.com/josephchen5/ROSberryPi/blob/master/images/螢幕快照%202018-04-21%20下午9.53.22.png)
