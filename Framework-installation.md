# Framework installation

Installing domoticPi library and service is as simple as running the “install.sh” bash script you can find in repository root directory: it will take care of all dependencies installation and domoticPi compilation stuff for you.

## What is installed on your system

DomoticPi library has some needed dependencies to get all the stuff working properly: the install script will check for _libmosquitto-dev_, _libhap_ and my implementation of the wiringPi library.
The last two libraries have other dependencies that you can check on respective documentations at [LibHAP repo](https://github.com/Ansaya/Personal-HomeKit-HAP) and at [wiringPi by Ansaya](https://github.com/Ansaya/wiringPi).

In the end, if all installation steps succeeded, you will have domoticPi static and dynamic libraries under _/use/local/lib_ and headers under _/use/local/include_. Finally domoticPi service is installed and registered with systemd manager with name “domoticpi”.