Welcome to the mk-blindcontrol V8 wiki!

Original MKSMARTHOUSE V2 Blind Control Kit 
![images1](https://user-images.githubusercontent.com/47653761/187600373-64eb039c-cc7e-43e5-8bb4-e54cc5ee2cd6.jpg)
For Installation and supply of kits including videos visit [MK SMARTHOUSE](https://www.mksmarthouse.com/)

# FEATURES 
 **GUI** integration for setup, firmware upgrade, resetting, changing settings on the Fly.

 **TASMOTA MQTT**  format and control option standards.

 **TELEMENTRY**. JSON format on controller. SSID, signal information, servo position etc.

 **SPEED**. Blind speed can be changed via MQTT command option and GUI.

 **AUTO OTA UPGRADE**. Initiate global or individual firmware upgrade command via MQTT option to all devices.

 **FIRMWARE Check** for firmware updates available from Repository Server.

 **BUTTON** Provision for external push button control for multi function. Open/close, set to 50% and reset. Requires easy modification to PCB and option enabled in GUI.

 **BATTERY SYSTEM** Provision for Battery/Solar operation with battery monitoring. Requires hardware modification and option enabled in GUI. 

 **DISCOVERY SSDP** enabled for network discovery on Windows machines. Device will be listed in Network Devices allowing support information and directly connecting to device via File Explorer.

 **Home Assistant Auto Discovery** Auto generation YMAL for Home assistant discovery. See note below for template being implemented

Openhab Auto Discovery Auto generation for Openhab platform. See note below for template.

# GUI

    Username and Password required for some options. Username, it will be admin. And Password will be password. Password can be changed in SETUP.
  ![Screenshot 2022-09-01 at 08-32-18 File MK-BlindControl](https://user-images.githubusercontent.com/47653761/187796683-466d3955-68dd-4368-ba30-7e331b54637a.png) 
 # FIRMWARE UPGRADE

![firmware](https://user-images.githubusercontent.com/47653761/187836701-9e7ceb7f-b915-4d84-b78c-91344df88116.png)


    MANUAL User Downloads from Repository and uploads via file manager.

    AUTO Automatically Download and install via OTA Server as setup in configuration OTAAuto path. Manual Reboot required.

    CHECK Connects to Repository Server for latest release and advises of installed version, release version and upgrade impact.

   **REBOOT** Restart controller via GUI .

   **RESET** Erase all settings, formats file system, restarts into AP setup mode.  Password =  password . (or password you changed to) .
              Username = admin.

   **ALIGN** This sets the servo motor to the correct OPEN position during initial install, use this after configuring other options , Swing  
            direction to close, motor

   **LIMIT SET** Set Open and Closed Limits via GUI slider.

![limitset](https://user-images.githubusercontent.com/47653761/187836740-9aab2203-d5aa-4dce-a22f-c02f7614139b.png)

   **SAVE** Save settings, and also force publish Auto Discovery if enabled.

   **FILE MANAGER**. Upload and download config files and device state data files.

![filemanager](https://user-images.githubusercontent.com/47653761/187836765-34710fd9-3536-47f6-ae91-480da633afe3.png)

   **SETUP** Configure settings such as MQTT topic, Controller Name, Speed, Swing direction etc.

![setup](https://user-images.githubusercontent.com/47653761/187836800-716cbbd8-86c3-4d3d-b48d-7550991f1b43.png)

# CONFIGURATION

  Host Device Name The name of the controller, also will be the ID shown in network. Eg.  BlindControl1.

   Device Friendly Name Device Friendly Name eg. Kitchen Blind

    Device Unique Name Device Friendly Name auto converted eg kitchen_blind

   MQTT Server MQTT server address. Eg 192.168.0.100.

  Device MQTT Topic. Device topic for scribing to MQTT. Eg BlindControl1. This can be different to Host name. such as kitchen blind.

   MQTT Port TCP port for MQTT Server connection. Eg 1883
.
   MQTT User ID user id to connect to MQTT Server

   MQTT Password to connect to MQTT Server if enabled.

    MQTT Authentication Set to TRUE if password required.

  Admin Password to access certain functions that are protected. Default is password. Can be changed in setup.

 OTAAuto path URL path to firmware mk-blindcontrol.bin can be your own OTA Server or REPO Server. http://mountaineagle-technologies.com.au/tasmota/mk-blindcontrol.bin

  Blind Speed blind opens and closes, SLOW or FAST.

   Motor Installed Side Position the servo motor is installed. LEFT or RIGHT.

   Swing Direction To Close From the open position the direction to close. UP or DOWN.

    Open Limit Open limit set position.

    Closed Limit Closed limit set position.

    Weight Slip Correction Blind will go from closed state to open before repositioning to intermediate range between 40 and 60 percent open. This is due to mechanical slip during weight transfer in this range. Default is on. Off will give incorrect positioning. Eg 45 degrees would be 60-70 degrees.

    Auto Discovery Enable for discovery YMAL generation into Home Assistant and Openhab .    ENABLED-BASIC, ENABLED-TILT, DISABLED. See notes

    Remote Button Connected Enable if remote push button connected for manual control. Default NO. (Requires hardware modification).

    Battery System Enable if device running on Battery/Solar setup, this is in Development stage. Default is NO. If YES the following will need Entering.

          Battery Capacity mAh Battery capacity in mAh eg.3600.

          System Power Watts Total power of device. Eg.0.4

          Battery check in Sec Checks Battery State monitor for cap discharge times.

 **Telemetry Update period** Time in seconds for Telemetry reporting. 

# MQTT Management commands :

    Topic cmnd/< Device Base Topic >/Restartwith payload 1 Will restart the controller. Eg cmnd/BlindControl2/Restart  payload 1

    Topic cmnd/< Device Base Topic >/upgrade with payload 1 Will download and install firmware from the OTA Server. Eg cmnd/BlindControl2/upgrade  payload 1. Note Reboot is automatically initiated.

    Topic cmnd/< Device Base Topic >/SPEED with payload SLOW or FAST will change the speed of the blind and save the new setting. Eg cmnd/BlindControl2/SPEED  payload SLOW

The TASMOTA global topic can be used for Restart and upgrade functions

cmnd/tasmotas/Restart payload 1 . Will restart all devices 

cmnd/tasmotas/upgrade payload 1 . Will upgrade all devices

cmnd/< Device Base Topic >/Config payload Set . Will broadcast Auto Discovery Home Assistant 


# Home Assistant Auto Discovery  with TILT
platform = "mqtt";

~ = _identifier;   Friendly converted. E.g. Kitchen Blind >> kitchen_blind

name = Friendly Name;   e.g. Kitchen Blind

unique_id = _identifier;   e.g kitchen_blind

command_topic = "cmnd/"+_identifier+"/POWER";

state_topic =  "stat/"+_identifier+"/STATE";

availability_topic = "tele/"+_identifier+"/LWT";

retain = false;

payload_open = "0";

payload_close = "100";

payload_stop = "STOP";

state_open = "0";      

state_closed = "100";   

payload_available = "Online";

payload_not_available = "Offline";

tilt_command_topic = "cmnd/"+_identifier+"/tilt";

tilt_status_topic = "stat/"+_identifier+"/tilt-state";

tilt_min = 0;

tilt_max = 100;

tilt_closed_value = 0;

tilt_opened_value = 100;

device_class = "blind";

# Home Assistant Auto Discovery  BASIC
platform = "mqtt";

~ = _identifier;     

name = Friendly Name;

unique_id = _identifier;

command_topic = "cmnd/"+_identifier+"/POWER";

state_topic =  "stat/"+_identifier+"/STATE";

availability_topic = "tele/"+_identifier+"/LWT";

retain = false;

payload_open = "0";

payload_close = "100";

payload_stop = "STOP";

state_open = "0";      

state_closed = "100";   

payload_available = "Online";

payload_not_available = "Offline";

device_class = "blind";


# OPENHAB basic discovery

![openhabdiscovery](https://user-images.githubusercontent.com/47653761/187838947-97046a63-d4f8-4565-a7c5-d6688c54ca45.png)
Openhab is based on sitemaps so you need to manually configure sitemap. see examples

![openhabsitemap](https://user-images.githubusercontent.com/47653761/187839806-346487ab-7677-43ec-b1ee-a5df97107998.png)

# TIPS

If you are using Home Assistant, make sure retain message is set to false in the YMAL file for the blind section.

Delete all Retained messages in MQTT for command power topics. Check Below links

https://youtu.be/dbSw6VkI-x4  Video on Retained messages

http://mqtt-explorer.com/    used to edit MQTT Data Base

# Remote Button Modification
![resistoradd](https://user-images.githubusercontent.com/47653761/187793431-e407ddaf-dbf2-4c06-8009-b5d5ac828fbd.jpg) ![button](https://user-images.githubusercontent.com/47653761/187793456-a14878d1-4eaf-4775-a4c1-d67a0010d0d8.jpg)
![switchtail](https://user-images.githubusercontent.com/47653761/187793652-f43c8762-08cd-471a-ad4d-d65d5cc25dd1.jpg)

# Two blind Control from single controller board Modification

The firmware has been modified to control 2 servo motors from independent Data lines instead of one.
This does require a modification to the circuit board   by soldering the control wire to a pin on the ESP chip as follows 


GPIO 13 aka D7 already part of PCB
GPIO 14 aka D5 requires solder connection to this PIN on ESP chip on Matt’s PCB

The positive and Negative are connected to the existing terminals for servo 
 

![image](https://user-images.githubusercontent.com/47653761/218038746-9e83b9cb-3f9b-4bd6-8864-a209327b0bef.png)

Note:- the second servo mirrors the first in movement it is a slave ONLY and can not be adjusted separately.
Manual physical trim adjustments is required to obtain Symmetry. 

