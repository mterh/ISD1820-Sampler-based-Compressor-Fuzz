# ISD1820-Sampler-based-Compressor-Fuzz
A whacky little circuit that misues and ISD1820 sampler chip as a compressor/fuzz

### Overview
This is a little circuit that can be used to make a lofi compressor/fuzz with an ISD1820 sampler chip. It is based around the Automatic Gain controll of the ISD1820. I found that changing the capacitor value from the recommended 4.7uF to something smaller creates interesting sub harmonic - esque sounds/weird behaviour and increasing the resistance distorts the signal. This way this simple circuit can be used for quite a lot of different things: Filtering (the Lowpass Filter of the ISD1820 has a nice sonic quality to it), Fuzz, Compression, Glitchy Weirdness. In the feedtrough mode of the ISD1820 (controlled by pin 12) the ROSC pin 9 controlls the cutoff frequency of a low pass filter. I also experimented with adding a phase splitter circuit in front to use the Mic_Ref input of the chip, but didnt find it to make a significant difference. Others have stated that the AGC doesnt work without using Pin 5 so maybe there are different versions of this chip floating around.

## Features
 - **Drive:** The Drive knob is the main controll of this circuit. All the way to the left (0 Ohm) it creates a very heavy compressor. If turned up the compression starts going more and more into fuzz teritory.
 - **Comp/??** In comp mode the circuit behaves compressor like at low drive settings. In ?? mode however weird things happen and it the circuit sounds octaver esque.
 - **Filter:**  Controlls the cutoff frequency of the lowpass filter.
 - **OUT:** Controls the volume of the output

### Schematic
![ISD1820 Comp/Fuzz Schematic](docs/ISD1820_Comp_schematic.png)
