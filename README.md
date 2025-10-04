# ESP-IDF-RTSP

RTSP streaming built on top of esp-idf framework. No Arduino or platformio support required. Built for the esp32-cam board. I built this with an intention to stream camera from a robot over to PC and do Computer Vision in PC and send wheel comands back to the robot.


Acts as an RTSP server, captures QVGA JPEG images from camera and sends it as MJPEG rtsp stream to clients.

VLC client not working
OpenCV client (test.py) working and displaying the captured video

Steps to reproduce
idf.py build
idf.py flash
./test.py

As this has got dependency on espressif/esp-camera and espp/rtsp projects, a live internet connection will be required to download the same during build.

Draws a fair amount of power. So if you see repeated reboots with brown out messages (when doing idf.py monitor), check the 5v input power supply line for loose connections.