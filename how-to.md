### Table of content

- [How to override the VNC password?](#user-content-overriding-vnc-password)
- [How to override the VNC resolution?](#user-content-overriding-vnc-resolution)
- [How to override the VNC user?](#user-content-overriding-vnc-user)
- [How to override the VNC blacklist parameters?](#user-content-overriding-vnc-blacklist-parameters)
- [How to use a pre-configured Firefox profile?](#user-content-use-pre-configured-firefox-profiles)
- [How to build an image with a pre-configured Firefox profile?](#user-content-create-images-with-pre-configured-firefox-profile)

## Overriding VNC password

The default VNC password is **headless**. To change it for a new container, simply provide its value through the environment variable **VNC_PW**:

> docker run -d -P **-e VNC_PW=newpassword** accetto/ubuntu-vnc-xfce-firefox

It's also possible to change the default VNC password for a new image using the build argument **VNC_PW**.

[TOC](#user-content-table-of-content)

## Overriding VNC resolution

The default VNC resolution is set to **1360x768** pixels. To change it for a new container, simply provide the new value through the environment variable **VNC\_RESOLUTION**:

> docker run -d -P **-e VNC_RESOLUTION=800x600** accetto/ubuntu-vnc-xfce-firefox

[TOC](#user-content-table-of-content)

## Overriding VNC user

To run a new container under a non-root user **2017:2000**, use the **user** parameter of the docker **run** command:

> docker run -d -P **--user 2017:2000** accetto/ubuntu-vnc-xfce-firefox

There will be some user limitations inside the container because of this simplified configuration. Depending on the use case, it could be seen as an advantage or a disadvantage.

Note that in this case the user must be specified numerically (as **uid** or **uid:gid**).

The **root** user on the other hand can be specified numerically or by its name (as **0**, **0:0**, **root** or **root:root**):

>docker run -d -P **--user root** accetto/ubuntu-vnc-xfce-firefox

Again, depending on the use case, running a container under the privileged **root** user could be seen as an advantage or a disadvantage. In any case, potential securiry risks should be considered.

[TOC](#user-content-table-of-content)

## Overriding VNC blacklist parameters

The VNC parameters **BlacklistTimeout** and **BlacklistThreshold** are configurable through the build arguments and environment variables **BLACKLIST_TIMEOUT** and **BLACKLIST_THRESHOLD**. Their original default values have been **10** and **5**, but since the version **1.1.3** they are set to **0** and **20**. It effectively disables the built-in VNC blacklisting. The original default values can be restored by using the following command:

> docker run -d -P **-e BLACKLIST_TIMEOUT=10 -e BLACKLIST_THRESHOLD=5** accetto/ubuntu-vnc-xfce-firefox

[TOC](#user-content-table-of-content)

## Use pre-configured Firefox profiles

Containers based on the image with Firefox ([accetto/ubuntu-vnc-xfce-firefox](https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox/)) can make use of the additional mounting point **/headless/.mozilla** and mount some externally accessible folder on it. It could be a local named volume (e.g. **my_Profile**) or a shared folder (e.g. **/share/homes/joe/fxprofile**).

The following container uses the shared folder **/share/homes/joe/fxprofile** for the Firefox profile data:

> docker run -d -P **-v /share/homes/joe/fxprofile:/headless/.mozilla** accetto/ubuntu-vnc-xfce-firefox

The shared profile folder can already be pre-loaded with some pre-configured Firefox profile data, or the default profile created during the first Firefox start can be overwritten afterwards. This way it's possible to create containers with prefabricated [Firefox](https://www.mozilla.org) browser configurations very quickly.

Make sure that the container has the correct access permissions to the volume folder. Note also that volumes survive container re-creation.

Be aware that the folder **/share/homes/joe/fxprofile** will be created if it hasn't existed yet and that it will belong to the **local host user account creating the container**. The access permissions to the volume folder must be adjusted afterwards, making sure that the user **headless:headless** from **inside the container** gets writing permissions to the folder. Otherwise Firefox fails to start ("Profile Missing" message). Note also that the volume folder will not be removed automatically after destroying the container.

[TOC](#user-content-table-of-content)

## Create images with pre-configured Firefox profile

Using a simple Dockerfile it is easy to create a new Docker image, which will already include a pre-configured Firefox profile data.

You can begin by starting [Firefox](https://www.mozilla.org) with parameter **P** (notice the capital 'P').

For example, on Linux type the following into the terminal window:

    firefox -P

On Windows type something like the following into the command prompt window:

    "C:\Program Files\Mozilla Firefox\firefox.exe" -P

The Firefox start-up dialog shows up and you can create a fresh new Firefox profile in a folder of your choice: 

![firefox-P](/uploads/46f6f25cb53a8635ea21892482707057/firefox-P.png)

Then you can start Firefox with the new profile and complete its configuration. You can even create the profile and configure it while working offline first.

Optionally do some cleaning afterwards and copy the whole Firefox profile folder (the folder named **firefox**) into the working folder in which you will build the new docker image.

For example, the provided [Dockerfile-firefox-profile](https://github.com/accetto/ubuntu-vnc-xfce.git) expects the Firefox profile data in the folder **./src/firefox/profile/** because it includes the following command line:

    COPY ./src/firefox/profile/ $HOME/.mozilla/

Using the provided [Dockerfile-firefox-profile](https://github.com/accetto/ubuntu-vnc-xfce.git) you can build the new image like this (do not overlook the period at the end):

    docker build -f Dockerfile-firefox-profile -t accetto/ubuntu-vnc-xfce-firefox-profile .

The new image **accetto/ubuntu-vnc-xfce-firefox-profile** will now included your very own Firefox configuration. This way it's easy to quickly create light-weight and pre-configured [Firefox](https://www.mozilla.org) browser containers.

[TOC](#user-content-table-of-content)