### My device doesn't pick up the wake word or picks up too many false positives

Try adjusting the wake word threshold. It is default set to 6 but play around with it until it works the best. The lower the setting the more it will detect but becomes more suseptable to fale positives. The higher it is, the more likley background noise will stop it detecting. Also see diagnostics overlay section.


---

### Can I use a custom wake word

You can utilise a custom wake word for OpenWakeWord but not yet for MicroWakeWord.  We exptect to provide a simple method to allow this for both in 0.12.0 release.

---

### Can I use a custom wake word sound

This is on the roadmap and will probably be in the 0.12.0 release.

---

### I can't find the source code for the Android app
This is held in a different repository from the integration and can be found [here](https://github.com/msp1974/ViewAssistCompanionApp)

---

### Can I launch an app on my Android device via VACA?
Yes, in the same function method as HACA supports.  See this PR for details - https://github.com/msp1974/ViewAssistCompanionApp/pull/8
