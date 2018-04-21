<!-- markdownlint-disable MD002 -->
<!-- markdownlint-disable MD041 -->

#### Table of content

- [How to create containers?](#user-content-creating-containers)
- [How to use the containers?](#user-content-using-containers)
- [How to override VNC password?](#user-content-overriding-vnc-password)
- [How to override VNC resolution?](#user-content-overriding-vnc-resolution)
- [How to override VNC user?](#user-content-overriding-vnc-user)
- [How to override VNC blacklist parameters?](#user-content-overriding-vnc-blacklist-parameters)
- [How to use pre-configured Firefox preferences?](#user-content-using-pre-configured-firefox-preferences)
- [How to build images with pre-configured Firefox preferences?](#user-content-building-images-with-pre-configured-firefox-preferences)
- [How to use pre-configured Firefox profiles?](#user-content-using-pre-configured-firefox-profiles)
- [How to build images with a pre-configured Firefox profile?](#user-content-building-images-with-pre-configured-firefox-profile)

[docker-ubuntu]: https://hub.docker.com/_/ubuntu/
[xfce]: http://www.xfce.org
[tigervnc]: http://tigervnc.org
[novnc]: https://github.com/kanaka/noVNC
[leafpad]: https://en.wikipedia.org/wiki/Leafpad
[tightvnc]: http://www.tightvnc.com
[firefox]: https://www.mozilla.org

[acceto-docker-vnc-base]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce/
[accetto-docker-vnc-firefox]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox/

[accetto-github-extras]: https://github.com/accetto/ubuntu-vnc-xfce/tree/master/extras
[accetto-github-dockerfile-firefox-preferences]: https://github.com/accetto/ubuntu-vnc-xfce/blob/master/extras/Dockerfile-firefox-preferences

## Creating containers

The [base image][acceto-docker-vnc-base] can be used for creating headless [Ubuntu][docker-ubuntu] containers with [Xfce][xfce] desktops, that are accessible over **VNC** or [noVNC][novnc]. Be aware that such containers run under the privileged **root** user by default.

The following container will not use any external volumes and it will listen on the **TCP** ports **25901** (VNC) and **26901** (noVNC):

```docker
docker run -d -p 25901:5901 -p 26901:6901 accetto/ubuntu-vnc-xfce
```

Containers created from the [image with Firefox][accetto-docker-vnc-firefox] run under the non-root user **headless:headless** by default.

The following container wil create or re-use the local named volume **my\_Documents** mounted as `/headless/Documents` and the local named volume **my\_Downloads** mounted as `/headless/Downloads`. Its Firefox profile will be created or re-used on the local named volume **my_Profile** mounted as `/headless/.mozilla`. The container will be accessible through the same **TCP** ports as the one above:

```docker
docker run -d -p 25901:5901 -p 26901:6901 -v my_Documents:/headless/Documents -v my_Downloads:/headless/Downloads -v my_Profile:/headless/.mozilla accetto/ubuntu-vnc-xfce-firefox
```

The following container will use the shared folder **/share/homes/joe/download** mounted as `/headless/Downloads` and it will be accessible through the same **TCP** ports:

```docker  
docker run -d -p 25901:5901 -p 26901:6901 -v /share/homes/joe/download:/headless/Downloads accetto/ubuntu-vnc-xfce-firefox
```

Be aware that the folder **/share/homes/joe/download** will be created if it hasn't existed yet and that it will not be removed automatically after destroying the container. It will also be necessary to adjust the access permissions, because the folder will belong to the local account creating the container.

[TOC](#user-content-table-of-content)

## Using containers

There are currently three ways, how to use the created containers remotely.

Note that the default VNC password for all three cases is **headless**.

### Over VNC

To be able to use the containers over **VNC**, a **VNC Viewer** is needed (e.g. [TigerVNC][tigervnc] or [TightVNC][tightvnc]).

The VNC Viewer should connect to the host running the container, pointing to the host's port mapped to the container's port **5901**. 

For example, if the container have been created on a host called **mynas** using the parameters described above, the VNC Viewer should connect to the URL `mynas:25901`.

### Over noVNC

To be able to use the containers over [noVNC][novnc], an **HTML5** capable web browser is needed. It means, that any modern web browser can be used.

The browser should navigate to the host running the container, pointing to the host's port mapped to the container's port **6901**.

However, since the version **1.2.0** the containers support also the **full noVNC client**, additionally to the previously supported **light noVNC client**. The connection URL differs slightly in both cases.

If the container have been created on a host called **mynas** using the parameters described above, then the web browser should navigate to the following URLs:

- full client: `http://mynas:26901/vnc.html`
- light client: `http://mynas:26901/vnc_lite.html`

It's also possible to provide the password like this:

- full client: `http://mynas:26901/vnc.html?password=headless`
- light client: `http://mynas:26901/vnc_lite.html?password=headless`

The most convenient way is to bookmark the used URLs.

[TOC](#user-content-table-of-content)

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

Again, depending on the use case, running a container under the privileged **root** user could be seen as an advantage or a disadvantage. In any case, potential security risks should be considered.

[TOC](#user-content-table-of-content)

## Overriding VNC blacklist parameters

The VNC parameters **BlacklistTimeout** and **BlacklistThreshold** are configurable through the build arguments and environment variables **BLACKLIST_TIMEOUT** and **BLACKLIST_THRESHOLD**. Their original default values have been **10** and **5**, but since the version **1.1.3** they are set to **0** and **20**. It effectively disables the built-in VNC blacklisting. The original default values can be restored by using the following command:

> docker run -d -P **-e BLACKLIST_TIMEOUT=10 -e BLACKLIST_THRESHOLD=5** accetto/ubuntu-vnc-xfce-firefox

[TOC](#user-content-table-of-content)

## Using pre-configured Firefox preferences

Containers created from the images with Firefox ([accetto/ubuntu-vnc-xfce-firefox](https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox/)) come with two configuration files you can put your default Firefox preferences in. These two files have slightly different functions and they are stored in different folders, but they are both editable by the non-root **VNC user**.

### user.js

The first file is named **user.js** and it is stored in the folder **/headless/.mozilla/firefox/profile0.default/**. The folder is a pre-created folder for the default Firefox profile, but it contains only the **user.js** file at first. The actual profile will be created by the Firefox itself on its first start.

You can rename the profile folder if you don't like the default name. However, you have to adjust the **/headless/.mozilla/firefox/profiles.ini** file accordingly:

<!-- markdownlint-disable MD009 -->
> [Profile0]  
> Name=default  
> IsRelative=1  
> Path=**profile0.default**  
> Default=1  

Preferences put into the **user.js** will be forced for each new Firefox session. However, the file has only profile scope. 

If the profile containing the **user.js** is deleted and a new one is created, then there will be no **user.js**. If that's what you want, then you can also delete the file alone. It will not be recreated automatically. 

However, if you change your mind or just made a mistake, then you can use the backup copy **/headless/.mozilla/firefox/user.js.txt**. Just put it into your new profile folder and renamed it to **user.js**.

The default **user.js** content looks currently like this:

<!-- spell-checker: disable -->

```javascript
// Issue #2: Firefox tab crashes "Gah. Your tab just crashed."
// Mitigate the tab crashing problem by forcing the following preferences:
user_pref("browser.tabs.remote.autostart", false);
user_pref("browser.tabs.remote.autostart.2", false);

// Add the preferences you want to force here.
// The preferences will be forced for each session, but only in the profile containing this file.
// There is also a backup copy of this file (/headless/.mozilla/firefox/user.js.txt).
// The VNC user ('headless:headless' by default) has got permissions to modify or delete this file.
```

### accetto-all.js

The second file is named **accetto-all.js** and it is stored in the folder **/usr/lib/firefox/browser/defaults/preferences/all-accetto.js**. The preferences put into this file will be also forced for each new Firefox sessions, but in all profiles. If you delete a profile and a create new file, these preferences will be always applied.

The file **accetto-all.js** is effectively empty because its content looks currently like this:

<!-- spell-checker: disable -->

```javascript
// Issue #2: Firefox tab crashes "Gah. Your tab just crashed."
// Mitigate the tab crashing problem by forcing the following preferences:
// user_pref("browser.tabs.remote.autostart", false);
// user_pref("browser.tabs.remote.autostart.2", false);
// Moved to 'user.js' so the users can control it.

// Add the preferences you want to force administratively here.
// The preferences will be forced for each session in all profiles.
// The VNC user ('headless:headless' by default) has got permissions to modify this file.
```

The non-root **VNC user** cannot delete the file itself, but can always delete or edit its content.

[TOC](#user-content-table-of-content)

## Building images with pre-configured Firefox preferences

Copying Firefox user preferences into the file **user.js** after creating a new container is really easy. However, you may prefer to embed your favorite preferences into a new image. Then you can create your very own browser containers even faster.

The ready-to-use Dockerfiles for creating such images are contained in the [repository][accetto-github-extras].

For example, if you use the file [Dockerfile-firefox-preferences][accetto-github-dockerfile-firefox-preferences], you have to put your preferences into the file **user.js** or **accetto-all.js**. The difference between them is explained [here](#user-content-using-pre-configured-firefox-preferences).

The both files are expected in the folder **./src/firefox/install** because the Dockerfile contains the following two lines:

```dockerfile
COPY ./src/firefox/install/user.js /headless/.mozilla/firefox/profile0.default
COPY ./src/firefox/install/user.js /headless/.mozilla/firefox/user.js.txt
```

Then you can build the image like this (do not overlook the period at the end of line):

```docker
docker build -f Dockerfile-firefox-preferences -t accetto/ubuntu-vnc-xfce-firefox-preferences .
```

The new image **accetto/ubuntu-vnc-xfce-firefox-preferences** will now include your very own Firefox preferences.

[TOC](#user-content-table-of-content)

## Using pre-configured Firefox profiles

Containers created from the images with Firefox ([accetto/ubuntu-vnc-xfce-firefox](https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox/)) can make use of the additional mounting point **/headless/.mozilla** and mount some externally accessible folder on it. It could be a local named volume (e.g. **my_Profile**) or a shared folder (e.g. **/share/homes/joe/fxprofile**).

The following container uses the shared folder **/share/homes/joe/fxprofile** for the Firefox profile data:

> docker run -d -P **-v /share/homes/joe/fxprofile:/headless/.mozilla** accetto/ubuntu-vnc-xfce-firefox

The shared profile folder can already be pre-loaded with some pre-configured Firefox profile data, or the default profile created during the first Firefox start can be overwritten afterwards. This way it's possible to create containers with prefabricated [Firefox](https://www.mozilla.org) browser configurations very quickly.

Make sure that the container has the correct access permissions to the volume folder. Note also that volumes survive container re-creation.

Be aware that the folder **/share/homes/joe/fxprofile** will be created if it hasn't existed yet and that it will belong to the **local host user account creating the container**. The access permissions to the volume folder must be adjusted afterwards, making sure that the user **headless:headless** from **inside the container** gets writing permissions to the folder. Otherwise Firefox fails to start ("Profile Missing" message). Note also that the volume folder will not be removed automatically after destroying the container.

[TOC](#user-content-table-of-content)

## Building images with pre-configured Firefox profile

Using a simple Dockerfile it is easy to create a new Docker image, which will already include a pre-configured Firefox profile data.

You can begin by starting [Firefox](https://www.mozilla.org) with parameter **P** (notice the capital 'P').

For example, on Linux type the following into the terminal window:

    firefox -P

On Windows type something like the following into the command prompt window:

    "C:\Program Files\Mozilla Firefox\firefox.exe" -P

The Firefox start-up dialog shows up and you can create a fresh new Firefox profile in a folder of your choice: 

![firefox-P](images/firefox-P.png)

Then you can start Firefox with the new profile and complete its configuration. You can even create the profile and configure it while working offline first.

Optionally do some cleaning afterwards and copy the whole Firefox profile folder (the folder named **firefox**) into the working folder in which you will build the new docker image.

For example, the provided [Dockerfile-firefox-profile](https://github.com/accetto/ubuntu-vnc-xfce.git) expects the Firefox profile data in the folder **./src/firefox/profile/** because it includes the following command line:

    COPY ./src/firefox/profile/ $HOME/.mozilla/

Using the provided [Dockerfile-firefox-profile](https://github.com/accetto/ubuntu-vnc-xfce.git) you can build the new image like this (do not overlook the period at the end of line):

    docker build -f Dockerfile-firefox-profile -t accetto/ubuntu-vnc-xfce-firefox-profile .

The new image **accetto/ubuntu-vnc-xfce-firefox-profile** will now include your very own Firefox profile. This way it's really easy to create pre-configured [Firefox](https://www.mozilla.org) browser containers.

[TOC](#user-content-table-of-content)
