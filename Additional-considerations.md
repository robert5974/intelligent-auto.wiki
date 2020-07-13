## Gotchas

### Brightness Control

There are options for which brightness module is utilized.  If you aren’t using the official Raspberry Pi 7” touchscreen, choose the “mocked” option.  In this mode however, adjusting the brightness does not actually change the screens brightness, it only changes the opacity of the window.

### Bluetooth

Authentication of bluetooth connections are not handled in the application (i.e. the first time you are connecting a device). To keep things simple, you could install a package like ```blueman``` which will prompt you for the necessary actions. If you are still having problems, you may need to try manually authenticating the bluetooth connection.

### OBD-II

There is currently no option for setting the OBD-II interface. Currently it is assumed that an adapter is connected on /dev/ttyUSB0.
Settings are saved periodically every 10 seconds (or anytime the save button is clicked).
Not all OpenAuto settings are accessible.


### Future Features/Enhancements (in no particular order)

*	Radio player (UI elements exist, just haven't had anything to interface with yet)
*	Support Bluetooth OBD-II/CANBUS adapter
*	Wireless hotspot controls
*	Modular OBD-II Data & Error Code tabs
*	Automatic Light/Dark mode (RTC capabilites)
*	Audio Equalizer
*	dashcam video tab
*	Ignore apsect ratio of OpenAuto for GStreamer backend