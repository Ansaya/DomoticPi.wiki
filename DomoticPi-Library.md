# DomoticPi library

The library is compiled by default both as static and dynamic library and installed under _/usr/local/lib_ along with its header files under _/usr/local/include/domoticPi_ and registered in ld cache. 

Integrating domoticPi with your own code let you exploit dynamic configuration features not yet available from systemd service, enables the developer in a deeper control on hardware triggered events and in better exception handling.

## Architecture overview
The core class of the library is the DomoticNode, which represents the software abstraction of the Raspberry Pi and encloses all module types organized in categories. This class should be instantiated only once on the device because of its nature; it can be initialized from the code or from a json configuration object through _from\_json_ method, which will take care of all modules initialization and registration in current domotic node.

IModule class represent the base module interface which unites all module types:
* IInput
* IOutput
* IComm

Each of the above module type identifies a specific module implementation respectively as an input module (button, etc.), an output module (switch, light, etc.) and a communication interface (mqtt, serial, i2c, etc.); each specific implementation is tied with its json initialization factory class (InputFactory, OutputFactory, CommFactory) which exposes a _from\_json_ method to properly load and register any module from a json configuration object.

Other than moduels ProgrammedEvent class has been implemented to represent interactions between input and output modules: a programmed event can be attached to an input specifying a trigger condition, when the condition is verified programmed actions on outputs are performed. NOTE: programmed events have been implemented mainly to expose input/output interaction in service implementation, if integrating the library in your code there could be many other ways to implement module interactions.

## Exceptions
DomoticPi library is compiled using C++17 and uses exceptions to notify erratic states. Each method throwing some exceptions has them reported in comments along with exception triggering state. Please always catch reported exception and handle error states properly in your code, exceptions in domoticPi library aren't optional, so deal with them.