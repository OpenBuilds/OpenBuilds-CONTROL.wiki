Instructions below are provided as-is and expects the user to be fluent in Linux, Electron, NodeJS and Git commands.  No support or assistance will be provided, this instructions is for those who want to venture where there is no support.   You are on your own! 


1.  Install Raspbian on a new SD (With Desktop). Boot it up, and get to a terminal.  Use the GUI mode though (Either monitor on HDMI, or via XRDP/VNC) - as this application needs a GUI to run. 
2.  Install NodeJS 8.x (Must be 8, dont use 10 or something)  ```curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -```  then run ```sudo apt-get install -y nodejs```
3.  Install git: ```sudo apt-get install git```
4.  Enable WebGL (Instructions courtesy of @sharmstr)
    1. In a terminal/console: sudo raspi-config Under "7 Advanced Options" / "A7 GL Driver" pick "G2 GL (Fake KMS)"
    2. On the Desktop: Preferences / Add Remove Software search for "Chrome" and pick "WebDriver driver for the Chromium Browser", click "OK"
5.  Clone this repo: ```cd ~/Desktop ; git clone https://github.com/OpenBuilds/SW-Machine-Drivers.git```
6.  Change into the directory: ```cd SW-Machine-Drivers```
7.  Install the prerequisites ```npm install```
8.  Run the Build: ```./node_modules/.bin/build --armv7l --linux tar.xz``` (Wait a couple minutes)
![https://github.com/OpenBuilds/SW-Machine-Drivers/raw/master/docs/pi-build.png](https://github.com/OpenBuilds/SW-Machine-Drivers/raw/master/docs/pi-build.png)
9.  Check the SW-Machine-Drivers/dist directory, you'll find a ```OpenBuildsCONTROL-1.0.??-armv7l.tar.xz``` file. This is your installer - extract it to wherever you want to run OpenBuilds Driver from.   For arguments sake lets say you extracted it to the Desktop of the Pi. You should end up with something like this: 
![https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-extracted.png](https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-extracted.png)

10.  Doubleclick the executable 'openbuildsmachinedriver'.  Choose Execute (Fun tip, if you are debugging, Execute in Terminal gives you a little extra logging to help)
![https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-executed.png](https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-executed.png)

11.  The OpenBuilds Machine Driver will start running in the Taskbar (Top right)
![https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-appbar.png](https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-appbar.png)

12.  Click the Icon in the Taskbar to bring up the UI: 
![https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-running.png](https://raw.githubusercontent.com/OpenBuilds/SW-Machine-Drivers/master/docs/pi-running.png)