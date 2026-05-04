There are a number of configuration options available in View Assist Companion App. It should work well with the default settings, but below is what each one does.

## Configuration

<img width="328" height="650" alt="image" src="https://github.com/user-attachments/assets/164b4f1a-ec70-4a3e-8e08-a79770fdded5" />
<img width="328" height="642" alt="image" src="https://github.com/user-attachments/assets/9e54578b-390e-4eb2-afad-33e3c5d73091" />


> [!NOTE]
> Due to the variation in device specifications and HA setups, not all setups will support all configuration options.  See our section on known device limitations

### Assistant
Allows you to select a specific Voice Assistant from your setup in HA for this device.  Or leave on preferred to use your default.

### Auto brightness
The turns on/off the auto brightness (sometimes called adaptive brightness) setting on your device.

### Continue Conversation (v0.4.0+)
When enabled, continue conversation will always restart listening after every interaction and timeout after 5s if no further command.  With it turned off, if the response is a question, VACA will continue to listen for a response, but if the response is not a question, the interaction will end.

### Dark mode
This sets your HA theme to dark mode (check your theme supports this)

### Ducking volume
Set the volume level the device will reduce any playing music to during a voice conversation/interaction/notification etc

### Finished speaking detection
Once the wake word has been detected the device send your spoken commands to your chosen conversation engine (as configured in your Voice Assistants settings in HA).  This determines the setting it will use to decide when you have finihsed speaking the command.

### Mic gain
This will increase or reduce the microphone gain level when sending audio to HA after the wake word has been detected.  In most cases, leaving this set to 0 should be fine but you can adjust it if your conversation engine does not accurately understand what you are saying.

### Motion detection (v0.8.0+ if device has a camera)
This enables the device to use its camera to detection motion in a room.  The range of detection will vary from device to device due to the different cameras but should be fairly successful within about 3-4m of the device.  A last movement sensor is provided and you can also enable wake on motion to wake the device when motion is detected.

### Music volume
Sets the media volume on the device (the stream the media player uses when playing music.  Media player announcements use the voice volume)

### Noise suppression level
Attempts to remove noise in the received audio (after wake word has been detected) to improve understanding.  In most cases leave this off but you can adjust to try and improve understanding of your issued command.

### Screen always on
Prevent the screen from going to sleep when the app is in the foreground.  Switching it off will allow the device to sleep according to its display sleep settings.

### Screen brightness
This adjusts the brightness level of your screen.  There is a lot of variation in how this is implemented across different devices.  On some devices, setting to 0 will turn the screen off and on others it will only redcue the brightness to a lower level. Also, some devices will not adjust the brightness level when Auto brightness is set, whereas others will.

### Screen on with bump (v0.8.0+ and only devices with accelerometer)
Due to many devices turning off the touch screen when in sleep mode, this attempts to make a wake on touch sensor.  It uses the devices accelerometer to detect the motion from a 'bump' on the device.  This may not work well with wall mounted or other fixed devices as they may not move enough to register a bump.

### Screen on with motion (v0.8.0+ and only on devices with camera support)
If motion is detected and the screen is off, it will wake up.  Requires that motion detection also be enabled.

### Screen on with proximity (v0.8.0+ and only devices with proximity sensors)
Many Android devices have proximity sensors.  They are the sensors that turn your screen off when you put your phone to your ear during a call.  Similar to the wake on bump function, we utilise this sensor to create a wake up action if your hand goes near the device due to the inability to wake by touch screen.

### Screen on with wake word
If your screen is off, when the wake word is detected, the screen will be turned on.  How long it stays on for is controlled by Keep screen on setting, the display timeout setting on your device or use of the Sleep screen button.

### Screen timeout
How long to wait before automatically turning the screen off.  For this to work, Screen always on must be turned off.

### Swipe to refresh
This enables a swipe down on the device screen to reload the browser page.

### Voice volume
This sets the notification volume of your device (the stream that all voice responses/announcements use).

### Wake word
Sets which wake word you want your device to response to.

### Wake word engine
There are 2 main wake word engine solutions (OpenWakeWord by dscripka and MicroWakeWord by the Open Home Foundation and adapted for Android by brownard).  They both have pros and cons but fundamentally, if you have a lower power device, MicroWakeWord uses about 25% of the cpu of OpenWakeWord.  Give both a try and see which is best for you, balancing detection and false detections.

### Wake word sound
Sets the sound your device will make when the wake word is detected

### Wake word threshold
Sets the accuracy level required by the wake word detection algorithm before deciding the wake word was spoken.  Make this higher if you get too many false detections and lower if you struggle to wake the device.  See the On screen diagnostics section for info on help to set this.

### Zoom (v0.6.0+)
This will allow changing the default zoom level of views.  Only really has an effect on views that are not part of VA and on the menu/tab bar.  Set to 0 to use the HA viewport settings (default zoom level).