This page will cover the topic of converting a Novation Launchpad into a joystick.  A MIDI device is typically used for music, and the signals cannot be read by the driver station and it will not be recognized as a joystick unless we run a virtual program that converts that MIDI signal into a joystick signal.  The github page linked is a project for an application that does just that.

https://github.com/jreneew2/Launchpad-Controller

You're going to have to have Visual Studio if you are rebuilding the application from this repository (not Visual Studio Code, the actual program Visual Studio).  Run the project with the Launchpad connected.