### My device doesn't pick up the wake word or picks up too many false positives

Try adjusting the wake word threshold. It is default set to 6 but play around with it until it works the best. The lower the setting the more it will detect but becomes more suseptable to fale positives. The higher it is, the more likley background noise will stop it detecting. Also see diagnostics overlay section.

---

### I dont understand how to turn the screen off on my device

There is some variation here with how devices will turn on/off their screens.

- Lenovo TSV - use the keep screen on switch and set the screen timeout on your device low. When keep screen on if set to off, it will sleep on this screne timeout. Turin keep screen on back to on, will wake up the screen.
- Lenovo LSD - use the brightness slider and set to 0 to turn screen off
- Lenovo SC2 - set auto brightness to off and then set brightness to 0.
- Other devices - try any of the above solutions. In the main, the more modern the device the more likley the TSV solution is the right answer.

---

### Can I use a custom wake word

v0.6.0 will bring the ability to download a custom onnx wake word file to your device and select that in HA as your devices wake word.  

---

### Can I use a custom wake word sound

This is on the roadmap but custom wake word was the priority which will be in v0.6.0+.

---

### I can't find the source code for the Android app
This is held in a different repository from the integration and can be found [here](https://github.com/msp1974/ViewAssistCompanionApp)
