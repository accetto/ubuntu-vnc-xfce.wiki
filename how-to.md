### Table of content

- [How to override VNC password?](#user-content-override-vnc-password)
- [How to override VNC resolution?](#user-content-override-vnc-resolution)
- [How to override VNC users?](#user-content-override-vnc-users)
- [How to override VNC blacklist parameters?](#user-content-override-vnc-blacklist-parameters)
- [How to use pre-configured Firefox profile?](#user-content-use-pre-configured-firefox-profile)
- [How to create image with pre-configured Firefox profile?](#user-content-create-image-with-pre-configured-firefox-profile)

## Override VNC password

The default VNC password is **headless**. To change it for a new container, simply provide its value through the environment variable **VNC_PW**:

> docker run -d -P **-e VNC_PW=newpassword** accetto/ubuntu-vnc-xfce-firefox

Using the build argument **VNC_PW** it's possible to change the default VNC password for a new image.

[TOC](#user-content-table-of-content)

## Override VNC resolution

The default VNC resolution is set to **1360x768** pixels. To change it for a new container, simply provide the value through the environment variable **VNC\_RESOLUTION**:

> docker run -d -P **-e VNC_RESOLUTION=800x600** accetto/ubuntu-vnc-xfce-firefox

[TOC](#user-content-table-of-content)

## Override VNC users

To run a new container under a non-root user **2017:2000**, use the **user** parameter of the docker **run** command:

> docker run -d -P **--user 2017:2000** accetto/ubuntu-vnc-xfce-firefox

There will be some user limitations inside the container because of the simplified configuration of such a user. Depending on the use case, it could be seen as an advantage or a disadvantage.

Note that in this case the user must be specified numerically (as **uid** or **uid:gid**).

The **root** user on the other hand can be specified numerically or by its name (as **0**, **0:0**, **root** or **root:root**):

>docker run -d -P **--user root** accetto/ubuntu-vnc-xfce-firefox

Again, depending on the use case, running a container under the privileged **root** user could be seen as an advantage or a disadvantage. In any case, you should be aware of potential securiry risks.

[TOC](#user-content-table-of-content)

## Override VNC blacklist parameters

The VNC parameters **BlacklistTimeout** and **BlacklistThreshold** are configurable through the build arguments and environment variables **BLACKLIST_TIMEOUT** and **BLACKLIST_THRESHOLD**. These VNC parameters are since version **1.1.3** set by default to **0** and **20**, effectively switching the built-in blacklisting off. They can be set to their previous default values using the following command:

> docker run -d -P **-e BLACKLIST_TIMEOUT=10 -e BLACKLIST_THRESHOLD=5** accetto/ubuntu-vnc-xfce-firefox

[TOC](#user-content-table-of-content)

## Use pre-configured Firefox profile

Containers based on the image with [Firefox](https://www.mozilla.org) can make use of the additional mounting point **/headless/.mozilla** and mount some externally accessible folder on it. It can be a local named volume (e.g. **my_Profile**) or a shared folder (e.g. **/share/homes/joe/fxprofile**).

The following container uses the shared folder **/share/homes/joe/fxprofile** for the Firefox profile data:

> docker run -d -P **-v /share/homes/joe/fxprofile:/headless/.mozilla** accetto/ubuntu-vnc-xfce-firefox

The shared profile folder can be already pre-loaded with some pre-configured Firefox profile data or the default profile created on the first Firefox run can be overwritten afterwards. That way it is possible to quickly create containers with prefabricated web browser configurations.

Make sure that the container has the correct access permissions to the volume folder. Note also that volumes survive container re-creation.

Be aware that the folder **/share/homes/joe/fxprofile** will be created if it hasn't existed yet and that it will belong to the local account creating the container. The access permission must be adjusted, so the user **headless:headless** from **inside the container** will get writing permissions to the folder. Otherwise Firefox fails to start ("Profile Missing" message). Note also that the folder will not be removed automatically after destroying the container.

[TOC](#user-content-table-of-content)

## Create image with pre-configured Firefox profile

TODO

[TOC](#user-content-table-of-content)