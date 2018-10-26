Instructions below are provided as-is and expects the user to be fluent in Linux, Electron, NodeJS and Git commands.  No support or assistance will be provided, this instructions is for those who want to venture where there is no support.   You are on your own! 


1.  Install Raspbian on a new SD (With Desktop). Boot it up, and get to a terminal.  Use the GUI mode though (Either monitor on HDMI, or via XRDP/VNC) - as this application needs a GUI to run. 
2.  Install NodeJS 8.x (Must be 8, dont use 10 or something)  ```curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -```  then run ```sudo apt-get install -y nodejs```
3.  Install git: ```sudo apt-get install git```
4.  Clone this repo: ```cd ~/Desktop ; git clone https://github.com/OpenBuilds/SW-Machine-Drivers.git```
5.  Change into the directory: ```cd SW-Machine-Drivers```
6.  Install the prerequisites ```npm install```
7.  Run the Build: ```sudo ./node_modules/.bin/build --linux --armv7l tar.gz```