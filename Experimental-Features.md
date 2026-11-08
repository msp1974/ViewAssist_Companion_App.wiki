Accessible via the quick action -> menu -> configuration option on the device, these are a collection of new functions that may or may not make it into the core app based on feedback and real world use.

## Voice Assistant

#### Supress Wake Sound
In the normal voice functionality, we do not mute the mic while the wake sound is playing to give a better, more equivalent to the commercial smart displays.  However, if you choose a spoken wake word detected sound (ie 'how can I help?') then this will be picked up as part of your spoken command.  Enabling this function will mute the mic during wake word detection sound playback.  The limitation being that you have to wait for the sound to finish before speaking the command.

#### Minimum Microphone Level
Unlike commercial smart displays, we let you use any hardware that meets the min requirements.  As such, there are many varying microphone input levels from the hardware which can mean some are more sensitive to unwanted whispering detection.  This allows you to set a min level before a device will trigger a wake word detection.

#### Microphone Callibration
This is in conjunction with the wake word arbitration.  As stated above, different hardware has different levels for mic input.  This will callibrate each device to a base ref level which is then used in wake word arbitration to provide an audio level factor to determine the nearest to you to be the one that handles the detection.

#### Wake Word Arbitration
HA has a very simplistic method of decideing which of multiple devices that have detected the wake word will handle it.  And that is based on the first one to send a detection message.  So, if your nearest device is a lower powered device, it will rarely win.  This arbitration will (if callibrated above) prioritise the nearest device.  If it can not determine which is nearest, it will use the last one to handle the wake word, then the highest detection score.  THis should give a much more appropriate decision in environments where multiple devices can hear the same wake word.

#### Ducking Scope
Built in group ducking will happen when a wake word is detected.  If devices are playing music, deciding which devices to duck can be a personal preference based on your house layout.  Here you can set options.  Area is the default option and will duck any music player (if it is playing) in the same HA area as the device handling the wake word.  Custom Zone allows you to define your own groupings using the custom ducking zone selector below.  You can also disable group ducking.

#### Custom Ducking Zone
When ducking scope is set to custom zone, this is the zone set for this device.