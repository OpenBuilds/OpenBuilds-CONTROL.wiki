### Broken

At this time, rather checkout https://github.com/OpenBuilds/OpenBuilds-CONTROL/wiki/Run-on-a-Raspberry-Pi-(No-Compile-Method)

Instructions below are provided as-is and expects the user to be fluent in Linux, Electron, NodeJS and Git commands.  No support or assistance will be provided, this instructions is for those who want to venture where there is no support.   You are on your own! (: Have fun! 


### 1.  Install Raspbian 

(last tested on 2019-04-08-raspbian-stretch.zip) on a new SD card (With Desktop). Boot it up, and get to a terminal.  Use the GUI mode though (Either monitor on HDMI, or via XRDP/VNC (https://openhardwarecoza.wordpress.com/2018/08/25/raspberry-pi-headless-remote-desktop/)) - as this application needs a GUI to run. 

### 2.  Update all your Pi Packages:
```
sudo apt-get update
sudo apt-get upgrade
```

### 3.  Make sure you have a newer version of libc6 installed, libc6 2.27 is needed.
  
NO WORKING SOLUTION AT THIS TIME, WAIT FOR NEXT VERSION OF RASBIAN (BUSTER) 
DISCUSSION AT https://github.com/OpenBuilds/OpenBuilds-CONTROL/issues/86

### 4.  Install NodeJS, Git and the WebGL Driver for Chromium
```
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y git
sudo apt-get install -y chromium-chromedriver
```

### 5.  Enable The A7 GL (Fake KMS) Driver to support WebGL
`sudo raspi-config` -> Under "7 Advanced Options" -> Select "A7 GL Driver" pick "G2 GL (Fake KMS)"

### 6.  Clone and Build OpenBuilds CONTROL
`cd ~/Desktop ; git clone https://github.com/OpenBuilds/OpenBuilds-CONTROL.git` (This will take a while)

`cd ~/Desktop/OpenBuilds-CONTROL`

`npm install --verbose` (This will take a while)

`./node_modules/.bin/build --armv7l --linux tar.xz` (This will take a while)


### 7.  Run the application

Check the `OpenBuilds-CONTROL/dist` directory, you'll find a `OpenBuildsCONTROL-1.0.xxx-armv7l.tar.xz` file. This is your installer - extract it to wherever you want to run OpenBuilds Driver from.   

Run `./openbuildscontrol` from the extracted directory

OpenBuilds CONTROL will start running in the Taskbar (Top right)
![https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-appbar.png](https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-appbar.png)

Click the Icon in the Taskbar to bring up the UI: 
![https://raw.githubusercontent.com/OpenBuilds/OpenBuilds-CONTROL/master/docs/RPI.PNG](https://raw.githubusercontent.com/OpenBuilds/OpenBuilds-CONTROL/master/docs/RPI.PNG)