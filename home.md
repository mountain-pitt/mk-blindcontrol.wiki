Welcome to the mk-blindcontrol wiki!


![images1](https://user-images.githubusercontent.com/47653761/187600373-64eb039c-cc7e-43e5-8bb4-e54cc5ee2cd6.jpg)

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
   
 # FIRMWARE UPGRADE

    MANUAL User Downloads from Repository and uploads via file manager.

    AUTO Automatically Download and install via OTA Server as setup in configuration OTAAuto path. Manual Reboot required.

    CHECK Connects to Repository Server for latest release and advises of installed version, release version and upgrade impact.

   **REBOOT** Restart controller via GUI .

   **RESET** Erase all settings, formats file system, restarts into AP setup mode.  Password =  password . (or password you changed to) .
              Username = admin.

   **ALIGN** This sets the servo motor to the correct OPEN position during initial install, use this after configuring other options , Swing  
            direction to close, motor

   **LIMIT SET** Set Open and Closed Limits via GUI slider.

   **SAVE** Save settings, and also force publish Auto Discovery if enabled.

   **FILE MANAGER**. Upload and download config files and device state data files.

   **SETUP** Configure settings such as MQTT topic, Controller Name, Speed, Swing direction etc.
