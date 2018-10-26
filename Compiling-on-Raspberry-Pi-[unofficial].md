Instructions below are provided as-is and expects the user to be fluent in Linux, Electron, NodeJS and Git commands.  No support or assistance will be provided, this instructions is for those who want to venture where there is no support.   You are on your own! 


1.  Install Raspbian on a new SD (With Desktop). Boot it up, and get to a terminal.  Use the GUI mode though (Either monitor on HDMI, or via XRDP/VNC) - as this application needs a GUI to run. 
2.  Install NodeJS 8.x (Must be 8, dont use 10 or something)  ```curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -```  then run ```sudo apt-get install -y nodejs```
3.  Install git: ```sudo apt-get install git```

4.  Fix SquashFS https://github.com/electron-userland/electron-builder-binaries/issues/14#issuecomment-387254947
(Because the included path is linux-arm64, and electron-builder is looking elsewhere and for armv7l binaries, so we symlink the system installed tools, not the ones under linux-arm64)
``` 
sudo apt-get install squashfs-tools 
mkdir -p ~/.cache/electron-builder/appimage/appimage-9.1.0/linux-arm/ 
ln -s `which mksquashfs` ~/.cache/electron-builder/appimage/appimage-9.1.0/linux-arm/mksquashfs
ln -s `which desktop-file-validate` ~/.cache/electron-builder/appimage/appimage-9.1.0/linux-arm/desktop-file-validate 
```  
5.  Clone this repo: ```cd ~/Desktop ; git clone https://github.com/OpenBuilds/SW-Machine-Drivers.git```
6.  Change into the directory: ```cd SW-Machine-Drivers```
7.  Install the prerequisites ```npm install```
8.  Run the Build: ```./node_modules/.bin/build --linux --armv7l tar.gz```