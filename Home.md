# Shinken Web User Interface

## Important information

As you may have noticed, the activity on the Shinken framework is very low since several months/years as of now :/ Since few months it also exists an alternative monitoring framework (Alignak).

 The Shinken Web User Interface is now compatibl with Shinken **and** Alignak frameworks.


*Please note that the screen captures used to illustrate some pages are not up to date with the most recent version!*

Shinken provides a self sufficient Web User Interface, which includes its own web server (No need to setup any other Web server). The WebUI is built with the most recent Javascript Bootstrap 3 library as to deliver a user interface compatible with a wide range of Web browsers.

It has been tested successfully with the last Shinken framework versions. As of today, it has been tested with Shinken 2.4.0 and 2.4.1 versions.

![Screenshots](https://github.com/shinken-monitoring/mod-webui/blob/develop/doc/animation.gif)

The Shinken WebUI is started at the same time as the Shinken broker. It is configured by setting a few basic parameters in several modules.

WebUI is built upon a main application and it uses several modules to delegate some actions:
- authentication modules, used to authenticate users that log in
- storing modules, used to make parameters persistent
- graphing modules, used to display graphs built from metrics
- logs module, used to make available hosts/services activity
- availability module, used to compute hosts availability

**The new WebUI embeds its own modules for authentication, storage, logs and availability, whereas simplifying installation and configuration.**

