1) Enable the GL Driver
sudo raspi-config -> Advanced -> GL Driver -> Enable "G2 GL (Fake KMS)" 

![](https://i.ibb.co/VNRZZHd/1-webgl-kms.png)

2) Run the following command in a terminal session on your Pi: (automated install script)
```curl -sL https://raw.githubusercontent.com/OpenBuilds/OpenBuilds-CONTROL/master/pi-install.sh | bash -```

![](https://i.ibb.co/728YCjh/complete.png)

_Tested on Sept 1st, 2020 against a clean install of RaspiOS 2020-08-20-raspios-buster-armhf.img_