![](http://s019.radikal.ru/i630/1707/c9/d1d4bea88e89.png)

**Project Description**
Turns web-camera into IP-camera with mjpeg streaming and access it over network. Usage of i-Lids (Imagery Library for Intelligent Detection Systems) and other data for surveillance systems development. Sends AVI, WMV, folder with images, web-camera data over the wire.

That's a very simple MJPEG streaming HTTP Web-Service. Security is almost absent. Input source: AVI, WMV, folder, web-camera.

![](http://s04.radikal.ru/i177/1707/2e/90865336ac5a.png)

Opening web-server:
http://127.0.0.1:1777/test.jpeg

# Browsers and MJPEG Streaming Support
Safari, Google Chrome, Opera - natively 
Internet Explorer - need external plugins
Firefox - does not support.

# Code

AForge.Net MJpegStream and
And http://www.codeproject.com/KB/audio-video/cameraviewer.aspx

Also you can write your own.

# Tested on the following video formats
- AVI (Codek: XVID)
- WMV

# What to do if my video file is not supported
Please convert it to supported format.
