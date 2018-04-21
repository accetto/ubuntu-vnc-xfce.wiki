#### Table of content

- [What ports are exposed?](#user-content-exposed-ports)
- [What external volumes are used?](#user-content-external-volumes)
- [What Ubuntu version is installed?](#user-content-checking-ubuntu-version)
- [What Firefox version is installed?](#user-content-checking-firefox-version)

## Exposed ports

Containers created from the images expose the following **TCP** ports:

- port **5901** is used for access via a VNC viewer (e.g. [TigerVNC](http://tigervnc.org/) or [TightVNC](http://www.tightvnc.com))
- port **6901** is used for access via a web browser with HTML5 support (noVNC)

[TOC](#user-content-table-of-content)

## External volumes

The images do not create or use any external volumes by default. However, the following mounting point is available in all images:

* `/headless/Documents`

The image with [Firefox](https://www.mozilla.org) adds two more mounting points:

* `/headless/Downloads`
* `/headless/.mozilla`

A volume mounted to the latter mounting point can be optionally pre-loaded with a pre-configured Firefox profile.

[TOC](#user-content-table-of-content)

## Checking Ubuntu version

You can check the Ubuntu version installed in the container by typing the following command into the terminal window:

```bash
lsb_release -a
```

The output will look similar to this:

<!-- spell-checker: disable -->

```text
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 17.10
Release:	17.10
Codename:	artful
```

[TOC](#user-content-table-of-content)

## Checking Firefox version

You can check the Firefox version installed in the container by typing the following command into the terminal window:

```bash
firefox -v
```

The output will look similar to this:

<!-- spell-checker: disable -->

```text
Mozilla Firefox 59.0.2
```

[TOC](#user-content-table-of-content)
