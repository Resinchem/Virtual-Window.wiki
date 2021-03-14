## Software Installation, Setup and Settings

This wiki page will cover the installation and setup of the Python application for the virtual window. It assumes you have familiarity of installing the operation system on the Raspberry Pi and setup of that system, such as connecting the Pi to your WiFi network.  This installation is based on Raspberry Pi OS Lite operating system.  If you need information or assistance on installing the OS on your Pi and completing the initial configuration, there are many, many articles and videos online.  I would recommend the official [Raspberry Pi Website](https://www.raspberrypi.org/software/) for obtaining the operating system and instructions on how to install and configure your Pi.

### Prerequisites
The Python application uses Python3.  This should be installed by default with current versions of the OS.

The following libraries and VLC application must be installed (the links provide more details if you need assistance with installation):

* [VLC Media Player](https://pimylifeup.com/raspberry-pi-vlc/)
* [VLC Python Library](https://pypi.org/project/python-vlc/)
* [paho-mqtt Python Library](https://pypi.org/project/paho-mqtt/)
* [Raspberry Pi GPIO Python Library](https://pypi.org/project/RPi.GPIO/)

### Installing the Python Application
There is no installation process for the Python application.  Simply create a folder on the Raspberry Pi (```/home/pi/vlc_player/``` is the default).  Copy the vlc_player.py file and the optional \/vids subfolder and sample videos to this folder on the Pi.  

### Configuring the Python Application
You will now need to edit and configure the Python application for your environment.  This includes items such as your MQTT broker details, URLs to your local (or remote) cameras, etc.  All settings are at the top of the Python file, under the Global Variable, Camera and Video sections, so they should be obvious and easy to locate.  Comments have been added to the code to assist as well. Open the vlc_player.py file with nano, vi or your text editor of choice.

#### MQTT Settings
```python
mqtt_server = "YOUR_SERVER_IP"
mqtt_user = "MQTT_USER"
mqtt_pw = "MQTT_PASSWORD"
mqtt_port = 1883
mqtt_keepalive = 60
mqtt_topic = "winpi/window/cmnd"  # application will subscribe to this topic
```
Edit the above lines to match your MQTT broker settings. The port (1883) and keepalive (60) are defaults and you should not need to change these unless you have a particular need. The ```mqtt_topic``` is the topic the application will subscribe to for accepting changes to the display mode, selecting a particular camera or video, etc.  You may change this, but if you plan on using any of the sample Home Assistant yaml files, you will also need to modify these to match the new mqtt_topic.

#### Camera Settings
There are two array sections where you define the cameras you wish to display, and these sections **must match**.  The following are the default sample files in the original Python application.  They will not work without modification to match your environment.
```python
cam_name = [
    "Backyard",
    "Front Yard",
    "Back Porch",
    "Family Room",
    "Garage"
    ]
cameras = [
    "rtsp://userid:password@192.168.1.100:554//h264Preview_01_sub",      # Reolink Exampes
    "rtsp://userid:password@192.168.1.101:554//h264Preview_01_sub",
    "rtsp://userid:password@192.168.1.102/live",                         # Wyze cam Examples
    "rtsp://userid:password@192.168.1.103/live",
    "rtsp://userid:password0@192.168.1.104/live"
    ]
```
The first array contains the friendly camera name, and is also the value you will pass via MQTT to display the desired camera.  Each entry in the ```cam_name``` array must align with the proper URL for that camera in the ```cameras``` array.  For example, the first URL in the ```cameras``` array above must be the URL for the "Backyard" camera.  The second URL must be for the "Front Yard", etc.

Refer to your particular camera documentation for the RTSP URL format.  The first two examples above show the format for Reolink cameras and the last three show the format for Wyze cameras (note that of this publication date, Wyze cams require custom firmware to support RTSP).

#### Video Settings
Similar to the camera section, the video setup consist of two arrays... a friendly name array for display and MQTT commands, and a second array of paths to the location of the video.  The one difference here is that if you opted to install the provided sample videos in a \/vid subfolder and used all the default paths on your Raspberry Pi, these should work without modification.
```python
vid_name = [
    "Beach 01",
    "Beach 02",
    "Beach 03",
    "Caribbean Dock",
    "Forest Stream",
    "Mountain Flowers",
    "Ocean Water",
    "Snowy Scene",
    "Waterfall 01",
    "Waterfall 02"
    ]
videos = [
    "/home/pi/vlc_player/vids/beach_sh03.mp4",    # for best performance, videos should be local on Pi
    "/home/pi/vlc_player/vids/beach_sh04.mp4",
    "/home/pi/vlc_player/vids/tropbeach01.mp4",
    "/home/pi/vlc_player/vids/carib_dock.mp4",
    "/home/pi/vlc_player/vids/river01.mp4",
    "/home/pi/vlc_player/vids/mountain.mp4",
    "/home/pi/vlc_player/vids/water_sea.mp4",
    "/home/pi/vlc_player/vids/snowscene.mp4",
    "/home/pi/vlc_player/vids/falls01.mp4",
    "/home/pi/vlc_player/vids/falls02.mp4"
    ]
```
You can change the display names in the ```vid_name``` if you wish to have different or more meaningful names to you.  If you installed application or the sample vids in a different location, you must update the paths in the ```video``` array.  You may also reorder, remove or add to this list.  But just like the cameras, the friendly names in the ```vid_name``` array **must** match up with the proper path in the ```videos``` array.

*A note on videos: VLC is set in the application to loop each video.  Due to performance issues and the need to load the full video for display, video loops should be kept to about 15 seconds in length.  If you run into issues, crashes or other problems with a particular video, try shortening the video or otherwise decreasing the overall video file size.*

#### Other Options Settings and Preferences
There are a few other options following the video section that you may change if desired and based on your preferences.
```python
cam_loop_sec = 25       # how often, in seconds, the camera changes when in loop mode
cur_cam_count = 0       # First camera to show (from array - zero based) when switching modes
vid_loop_sec = 120      # how often, in seconds, to show each video when in loop mode
cur_vid_count = 0       # First video to show (from array - zero based) when switching modes
cur_play_mode = "cam"   # Initial launch mode. Vaild values are "cam" and "vid"
```
These are basically self-explanatory.  However, when 'loop' is used in this context, it does not refer to the length of the loop of a single video.  Instead, this refers to the length of time that a particular camera or video is shown before automatically moving to the next camera or video when the application has been placed in camera or video loop mode (either via physical buttons or via MQTT commands)

#### Running the Application
Once you have edited and saved the Python application for your environment and preferences.  The application may be run by issuing the following command: ```python3 vlc_player.py```

If you want to have the application launch automatically when the Pi boots, there are multiple ways of making this happen.  Because I use the monitor and Pi for multiple other things, I opted not to do this.  But you can simply search for "Run a Raspberry Pi application on start up" for assistance.

