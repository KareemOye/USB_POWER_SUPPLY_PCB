# USB Power Supply (12 V to 5 V)
![Finished board](v01/Images/USBPOWER_V01_IMAGE1%20copy.png)
![Finished board](v01/Images/USBPOWER_V01_IMAGE2%20copy.png)

I started this project shortly before beginning my electrical engineering
studies, as a way to learn electronics and circuit design through hands-on
experience. A 12 V to 5 V USB step-down supply seemed like a good first PCB
build, and having now designed and assembled it, I think that was a accurate assessment.


 ## Design

I went with a buck converter rather than a linear regulator, since dropping
12 V to 5 V linearly would waste a very significant amount of power as heat. 
The LM2596S-ADJ handles the switching, and a 1N5822 Schottky diode carries the 
inductor current while the internal switch is off. The feedback pin regulates 
to 1.23 V, so the 3.6 kΩ and 1.2 kΩ divider sets the output to about 4.9 V, 
and a 47 µH inductor smooths the current.

On the input side, a 1.6 A slow-blow fuse protects against shorts and a
470 µF capacitor supplies the pulsed current the converter draws when
switching. At the output, a 330 µF electrolytic and a 100 nF ceramic reduce
ripple, the USB D+ and D- lines are shorted so devices recognise it as a
charger, and a power LED shows when the output is live.

![Schematic](v01/Images/USBPOWER_V01_SCHEMATIC.png)



## PCB

The board is a 2-layer approximately 145 × 38 mm design routed in
KiCad, with one SMD component and the rest being through-hole and a ground 
pour on the bottom layer. I kept the input capacitor, LM2596, diode and
inductor close together to keep the high-current switching loop small, which
reduces noise and ringing.

The feedback trace is routed away from the inductor and switching node so
the output regulation isn't disturbed, and the power traces are widened to
1 mm to handle the current. 

![3D render of the board](v01/Images/USBPOWER_V01_3DVIEWER.png)

## Testing & Measurement

### Efficiency

I measured efficiency at three input voltages (9 V, 12 V and 15 V), with output loads
from no load up to 1.5 A, which is the current rating of the USB connector. At each
point I logged input voltage and current as well as output voltage and current. Efficiency
is calculated as P_out / P_in.

![Efficiency graph](v01/Images/Efficiency_vs_OutputCurrent.png)

Efficiency peaks at about 80% between 0.5 A and 1 A at every input voltage. The best
result was 80.7% at 12 V in and 1 A output. At light load, efficiency is limited by fixed
losses. The no-load input current was 9 mA at all three voltages, so the idle power
rises with input voltage, from 0.081 W at 9 V to 0.135 W at 15 V. This is why 9 V
gives the best efficiency at 0.1 A (70.7%) and 15 V the worst (66.8%). At full load
the order reverses. At 9 V the duty cycle is higher, so the LM2596's internal switch
conducts for more of each cycle, and efficiency falls to 74.2% at 1.5 A. At 12 V and
15 V it holds at about 77%.

Across every load and input voltage the output stayed between 4.90 V and 4.92 V.

### Output ripple

I measured output ripple with an R&S RTB2004 oscilloscope, using AC coupling, the 20 MHz bandwidth limit and a 10:1 probe with the ground spring, probed directly at the output. The input voltage was 12 V for all ripple measurements.

#### Noise floor

Before measuring ripple, I checked the noise floor by clipping the probe tip to its own ground spring at the output while the converter was running, with the same scope settings. The baseline is only a few millivolts. The measured peak to peak of about 38 mV comes almost entirely from short spikes at the switching edges. These spikes are pickup from the switch node, not real output ripple.

![Noise floor check](v01/Images/Floorcheck.PNG)

#### Ripple vs load

| Load (A) | Ripple Vpp (mV) | Mode |
|---|---|---|
| 0 | 27 | Light Load |
| 0.1 | 75 | DCM |
| 0.25 | 122 | CCM |
| 0.5 | 123 | CCM |
| 1.0 | 124 | CCM |
| 1.5 | 127 | CCM |

The switching frequency was about 156 kHz at every load, within the LM2596's 150 kHz nominal range. At 0.1 A and below the converter runs in discontinuous conduction mode (DCM): the inductor current reaches zero each cycle, which shows up as ringing at the bottom of the waveform. From 0.25 A upwards it is in continuous conduction mode (CCM), and the ripple is a clean triangle that stays almost constant at about 125 mV up to full load. The Vpp values include the short spikes at the switching edges seen in the noise floor check; the triangle itself is closer to 100 mV.

![Output ripple at 0.1 A](v01/Images/0.1A_ripple.PNG)

![Output ripple at 1.5 A](v01/Images/1.5A_ripple.PNG)

Other captures: [0 A](v01/Images/0.0A_ripple.PNG), [0.25 A](v01/Images/0.25A_ripple.PNG), [0.5 A](v01/Images/0.5A_ripple.PNG), [1.0 A](v01/Images/1.0A_ripple.PNG)

*Note: the statistics panel on the captures was not reset between measurements, so its values are not valid. Figures in the text are read from the live Vpp measurement.*

### Switch node

I measured the switch node (the LM2596 OUTPUT pin, where the diode and inductor meet) at 12 V input, with DC coupling and the 10:1 probe, at light load (0.1 A) and full load (1.5 A).

At 1.5 A the waveform is a clean square wave at about 155 kHz. While the internal switch is on, the node sits at about 10.2 V, below the 12 V input mainly because of the voltage drop across the switch. While it is off, the inductor current flows through the Schottky diode and the node sits just below ground, at about -0.8 V. The duty cycle is about 49%.

![Switch node at 1.5 A](v01/Images/1.5A_switchnode.PNG)

At 0.1 A the converter is in DCM. The on time is shorter, about 1.9 µs (duty cycle about 29%). After the switch turns off, the diode conducts for about 2.3 µs until the inductor current reaches zero. The diode then stops conducting, and the inductor rings with the parasitic capacitance at the switch node, around the 4.9 V output level, at roughly 1.3 MHz until the next cycle starts. This ringing is normal in DCM, and it is the same wobble visible at the bottom of the 0.1 A ripple waveform.

![Switch node at 0.1 A](v01/Images/0.1A_switchnode.PNG)

### Thermal

I took thermal images with a FLIR camera at 1.5 A load and 12 V input, after the board had been running for approximately 10 minutes. Room temperature was about 22 °C.

| Component | Temperature (°C) | Rise above ambient (°C) |
|---|---|---|
| LM2596 regulator IC | ~45 | ~23 |
| Schottky diode | ~56 | ~34 |

The diode is the hottest part on the board, which is expected, since it carries the full load current for the whole off time of each cycle (about half the period at 1.5 A). Both temperatures are well within safe limits for continuous operation.

The LM2596's metal tab has low emissivity, so its actual temperature is higher than the camera shows.

![LM2596 at 1.5 A](v01/Images/thermal_ic.jpg)

![Schottky diode at 1.5 A](v01/Images/thermal_diode.jpg)

## What I learned

This was my first time taking a circuit all the way from schematic to a working, tested board. I learned how to choose supporting components from a datasheet, how much layout matters in a switching circuit, and the practical side of footprints, ordering parts and hand soldering. Testing taught me how to measure output ripple, switch node waveforms, efficiency and temperature, and what those results say about the design.

Looking back, the layout is spread out and wasn't optimized for size or performance. The next revision uses SMD components, a tighter layout and a 4-layer stackup, bringing the board down from 145 × 38 mm to 41 × 37 mm, about 72% less area.

## Next revision (in progress)

I am making a second board with the same function but a far more compact 4-layer
design, 41 × 37 mm, built around the TI LMR33630. Unlike the LM2596, it's
a synchronous converter with an integrated low-side switch, so the Schottky
diode is gone and efficiency should improve, especially at higher loads. It
also switches at 400 kHz instead of 150 kHz, which allows a smaller 10 µH
inductor and ceramic output capacitors in place of the large electrolytic.
The divider is now 100 kΩ / 24.9 kΩ against a 1.0 V reference, which would 
make the output 5.02&nbsp;V according to calculation.

The board has already been designed and routed in KiCad, so the remaining
steps are ordering parts, assembly and testing.

Once the second board is assembled and ready I'll compare the two boards on 
efficiency, output ripple and temperature.

<img src="https://github.com/KareemOye/USB_POWER_SUPPLY_PCB/blob/main/v02%20(in%20progress)%20/USBPOWER_V02_SCHEMATIC.png?raw=true">

<img src="https://github.com/KareemOye/USB_POWER_SUPPLY_PCB/blob/main/v02%20(in%20progress)%20/USBPOWER_V02_3DVIEWER.png?raw=true" width="500">



