## Create AVD
- Android AVD manager
    * http://developer.android.com/tools/devices/managing-avds.html
    * run `android avd` in terminal
    * create 

- Use Hardware accelerator
    * `cd ANDROID_SDK_HOME/extras/intel/Hardware_Accelerated_Execution_Manager/`
    * `chmod 755 silent_install.sh`
    * `sudo ./silent_install.sh`

- Mock geolocation in emulator
    * `telnet localhost 5554`
    * `geo fix -73.880130 40.752792`
    *  http://www.latlong.net/convert-address-to-lat-long.html