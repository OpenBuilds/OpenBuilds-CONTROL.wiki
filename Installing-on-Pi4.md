#### note:  no technical support is offered for Pi installs. These instructions are provided so knowledgeable linux users can install CONTROL if they so wish, knowing that it is unsupported, not recommended, and you will have to resolve any issues with the installation yourself. Officially CONTROL only runs on Windows, Mac and x86 Linux ####

1) Enable the GL Driver

Run ```sudo raspi-config``` -> 7. Advanced Options -> A2: GL Driver -> Enable "G2: GL (Fake KMS) OpenGL desktop driver with fake KMS"

![](https://i.ibb.co/fYtvFr7/1-webgl-kms.png)

2) Run the following command in a terminal session on your Pi: (automated install script)

```curl -sL https://raw.githubusercontent.com/OpenBuilds/OpenBuilds-CONTROL/master/pi-install.sh | bash -```

![](https://i.ibb.co/FnwvW5N/complete.png)

3) Launch CONTROL from the menu or desktop shortcuts:

![](https://i.ibb.co/Tc0nT6n/menus.png)

* _Tested on May 13th, 2021 against a clean install of RaspiOS 2021-03-04-raspios-buster-armhf.img_
* _Special thanks to [theshort](https://openbuilds.com/members/theshort.60920/) for contributing toward Raspberry Pi support for CONTROL_