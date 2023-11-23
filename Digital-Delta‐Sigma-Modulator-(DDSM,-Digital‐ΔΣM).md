Digital ΔΣ Modulator has been widely used in Fractional-N PLL, Audio-DAC, etc, by both academia and industry. These days people are even applying it to ΔΣ ADCs for bio-signal acquisition.

J. Huang and P. P. Mercier, "[A Distortion-Free VCO-Based Sensor-to-Digital Front-End Achieving 178.9dB FoM and 128dB SFDR with a Calibration-Free Differential Pulse-Code Modulation Technique](https://doi.org/10.1109/ISSCC42613.2021.9365950)," ISSCC 2021

I also did Verilog RTL design, logic synthesis, place-and-route, and chip measurements of the digital ΔΣ modulator before, but I still remember struggling to find the literature to study the principle of this circuit.

We can see many materials out there on the web, for getting into ΔΣ modulators, especially with "Analog-Input + Digital-Output", which is ADC. But the digital ΔΣ modulators are operating with "Digital-Input + Digital-Output" and there is too limited stuff to study REALLY basic principles.

Maybe I am not good at Googling, or maybe I am not smart enough thus find myself following up on the basics of digital ΔΣ modulators very hard. Maybe some people find these things very easy, like "Oh it's not different from ΔΣ ADC", then I would envy you 😢.

This article is for those folks who are feeling very similar way as I did.

<br><br>

---

<br><br>

Digital ΔΣ modulator converts multi-bit digital input data into the lower-bit stream while maintaining the effective resolution of the data. This is achievable by spreading out the low-bit data in the time domain, and the original data can be recovered after averaging it out. Of course, as we are trying to represent the high-precision data with low-precision data, we are facing quantization/truncation errors that must be dealt with carefully.



Writing ...

<br><br>

---

**Kwantae Kim**<br>
<img src='https://github.com/KwantaeKim/open-source-circuit/blob/main/images/graduation-cap-solid-2.png?raw=true' width='2%'>
<a href='https://scholar.google.com/citations?user=YcWEaGIAAAAJ&hl=en' target='_blank'>Google Scholar</a>
<br>
<img src='https://github.com/KwantaeKim/open-source-circuit/blob/main/images/linkedin-brands-2.png?raw=true' width='2%'> [Linkedin](https://www.linkedin.com/in/kwantae-kim-930365141/)<br>
<img src='https://github.com/KwantaeKim/open-source-circuit/blob/main/images/house-user-solid-2.png?raw=true' width='2%'> [Web Page](https://circuit.ee.ethz.ch)<br>