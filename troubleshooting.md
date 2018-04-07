### Table of content

- [VNC Viewer connection problem "Too many security failures"](#user-content-vnc-viewer-connection-problem-too-many-security-failures)
- [Firefox tab crashes "Gah. Your tab just crashed."](#user-content-firefox-tab-crashes-gah-your-tab-just-crashed)

## VNC Viewer connection problem "Too many security failures"

This problem has been reported for containers running on [QNAP](https://www.qnap.com/en/)'s [Container Station](https://www.qnap.com/solution/container_station/en/), when connecting with [TigerVNC](http://tigervnc.org) Viewer. The containers have been created from images older than version **1.1.3** 

The problem has been caused by the VNC built-in blacklist policy, which was too tight. It has been mitigated in the version **1.1.3** by switching the blacklisting off:

```
BlacklistTimetout = 0
BlacklistThreshold = 20
```

Build arguments and environment variables **BLACKLIST_TIMEOUT** and **BLACKLIST_THRESHOLD**, available since version **1.1.3**, allow further customization in environments, where tighter blacklisting rules are required. Their original default value were:

```
BlacklistTimetout = 10
BlacklistThreshold = 5
```

[TOC](#user-content-table-of-content)

## Firefox tab crashes "Gah. Your tab just crashed."

Sometimes Firefox tab crashes with the message "Gah. Your tab just crashed.". It's only possible to "Close Tab" or "Restore This Tab". However, after restoring it crashes again. It happens only on some websites.

It is caused by a documented problem in [Firefox](https://www.mozilla.org). It can be mitigated by changing the following Firefox preferences:

```
browser.tabs.remote.autostart
browser.tabs.remote.autostart.2
```

Open the Firefox Configuration Editor by navigating to **about:config** and set the above preferences to **false**:

![Firefox_preferences_browser_tabs](/uploads/d64a1cb2fe227e65a33c738ba2c81ccf/Firefox_preferences_browser_tabs.png)

[TOC](#user-content-table-of-content)