Instructions below are provided as-is and expects the user to be fluent in Linux, Electron, NodeJS and Git commands.  No support or assistance will be provided, this instructions is for those who want to venture where there is no support.   You are on your own! (: Have fun! 

![Screenshot of OpenBuilds CONTROL on Raspberry Pi3 running Rasbian Buster](https://i.ibb.co/hmW4ZTJ/rpi3.png)

### 1.  Install Raspbian 

(last tested on 2019-07-10-raspbian-buster.zip) on a new SD card (With Desktop). Boot it up, and get to a terminal.  Use the GUI mode though (Either monitor on HDMI, or via XRDP/VNC (https://openhardwarecoza.wordpress.com/2018/08/25/raspberry-pi-headless-remote-desktop/)) - as this application needs a GUI to run. 

### 2.  Update all your Pi Packages:
```
sudo apt-get update
sudo apt-get upgrade
```

### 3.  Install NodeJS, Git and the WebGL Driver for Chromium
```
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y npm
sudo npm install -g npm@latest
sudo apt-get install -y git
sudo apt-get install -y chromium-chromedriver
```

### 4.  Enable The A7 GL (Fake KMS) Driver to support WebGL
`sudo raspi-config` -> Under "7 Advanced Options" -> Select "A7 GL Driver" pick "G2 GL (Fake KMS)"

### 5.  Clone OpenBuilds CONTROL
`cd ~/Desktop ; git clone https://github.com/OpenBuilds/OpenBuilds-CONTROL.git`

### 6. Install and rebuild dependencies
`cd ~/Desktop/OpenBuilds-CONTROL ; npm install`  (This will take a while)

`npm rebuild`

### 7.  Run OpenBuildsCONTROL
`cd ~/Desktop/OpenBuilds-CONTROL ; node index.js`




