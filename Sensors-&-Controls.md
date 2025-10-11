Besides the many configuration options, View Assist Companion App provides a number of HA sensor and control entities.

## Controls

### Alarm (v0.6.0+)
This enables/disables the inbuilt alarm sound on the VACA app.  It is primarily designed for use with automations for things like timers but can be used however you wish.

### Do not disturb
This will turn off all sound on the device but keep the microphone active

### Media player
A HA media player entity that can be used to play radio via the Radio browser or music via various music integrations/addons.  Tested with Music Assistant.

### Mute
Mute the microphone on the device.

### Refresh
Refresh the browser on the device to reload the page.  Same as the swipe to refresh but can be done without touching the device.

### Wake
Wake the device.  Same as the device detecting the wake word but without needing to say the wake word.  Once woken, you can issue a voice command to the device.

### Zoom (v0.6.0+)
This will allow changing the default zoom level of views.  Only really has an effect on views that are not part of VA and on the menu/tab bar.  Set to 0 to use the HA viewport settings (default zoom level).


## Sensors

### Intent
Shows the resulting intent detail of the issued command.  The attributes of this sensor show detail of affected entities etc.

### Light level
The detected light level from your device.  This can be used in automations that depend on light or dark in a room.

### Orientation
The orientation of the device.  This can be used to display a different dashboard depending on the device orientation.

### STT
The speach to text sensor.  Displays the last issued voice command as heard by your chosen STT engine.

### TTS
The text to speach sensor.  This displays the last response from your chosen conversation engine (ie HA, Gemini, ChatGPT etc)