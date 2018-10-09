# DomoticPi service

This service is offered as part of the domoticPi library for users who just want to exploit built-in features without integrating domoticPi in other applications: it is integrated with systemd and installed by default from _install.sh_ script.

The executable is installed under _/usr/local/etc/domoticPi_ directory where you need to add the json configuration file with your hardware configuration (inputs, outputs and communications modules) and service preferences to be loaded at startup.

## External service interaction
No external communication has been implemented until now: the only interaction is available through systemd commands start|stop|status, so each configuration update will require a service restart.