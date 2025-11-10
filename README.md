# ISD1820-Sampler-based-Compressor-Fuzz
A whacky little circuit that misues and ISD1820 sampler chip as a compressor/fuzz

### Overview
This circuit creates a lo-fi compressor/fuzz using the ISD1820’s automatic gain control (AGC). Changing the AGC timing capacitor from the recommended 4.7 µF to a smaller value introduces subharmonic-like artifacts and quirky behavior; increasing the series resistance pushes the circuit toward distortion. As a result, this simple build can act as a filter (the ISD1820’s internal low-pass has a pleasant character), a fuzz, a compressor, or a source of glitchy weirdness. In feed-through mode (pin 12), ROSC (pin 9) sets the cutoff of the internal low-pass filter. I also tried to use a phase splitter to feed the Mic_Ref input, but didnt find it to make a significant difference. Others have reported that the AGC doesn’t work without using pin 5 (Mic_ref), so there may be different chip versions in circulation.

## Features
 - **Drive:** Main control for the circuit. Fully counter-clockwise (≈0 Ω) acts like a heavy compressor; turning it up transitions from compression into fuzz.
 - **Comp/??** In Comp mode, low Drive settings behave like a compressor. In ?? mode, the circuit produces octave-ish artifacts and other odd behaviors.
 - **Filter:**  Controlls the cutoff frequency of the lowpass filter.
 - **OUT:** Sets the volume of the output

### Schematic
![ISD1820 Comp/Fuzz Schematic](Docs/ISD1820_Comp_schematic.png)
