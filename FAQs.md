### My device doesn't pick up the wake word or picks up too many false positives

Try adjusting the wake word threshold. It is default set to 6 but play around with it until it works the best. The lower the setting the more it will detect but becomes more suseptable to fale positives. The higher it is, the more likley background noise will stop it detecting. Also see diagnostics overlay section.


---

### Can I use a custom wake word

v0.6.0 will bring the ability to download a custom onnx wake word file to your device and select that in HA as your devices wake word.  

---

### Can I use a custom wake word sound

This is on the roadmap but custom wake word was the priority which will be in v0.6.0+.

---

### I can't find the source code for the Android app
This is held in a different repository from the integration and can be found [here](https://github.com/msp1974/ViewAssistCompanionApp)
