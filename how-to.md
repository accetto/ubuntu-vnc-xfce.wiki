### Table of content

- [How to override VNC password?](#user-content-override-vnc-password)
- [How to override VNC resolution?](#user-content-override-vnc-resolution)
- [How to override VNC user?](#user-content-override-vncuser)
- [How to override VNC blacklist parameters?](#user-content-override-vnc-blacklist-parameters)
- [How to use pre-configured Firefox profile?](#user-content-use-pre-configured-firefox-profile)
- [How to create image with pre-configured Firefox profile?](#user-content-create-image-with-pre-configured-firefox-profile)

## Override VNC password

The default VNC password is **headless**. To change it for a new container, simply provide its value through the environment variable **VNC_PW**:

> docker run -d -p 25901:5901 -p 26901:6901 **-e "VNC_PW=newpassword"** accetto/ubuntu-vnc-xfce-firefox

Using the build argument **VNC_PW** it's possible to change the default VNC password for a new image.

## Override VNC resolution

The default VNC resolution is currently set to **1360x768** pixels. To change it for a new container, simply provide the value through the environment variable **VNC\_RESOLUTION**:

> docker run -it -p 25901:5901 -p 26901:6901 **-e "VNC_RESOLUTION=800x600"** accetto/ubuntu-vnc-xfce-firefox

## Override VNC user

TODO

## Override VNC blacklist parameters

TODO

## Use pre-configured Firefox profile

TODO

## Create image with pre-configured Firefox profile

TODO

