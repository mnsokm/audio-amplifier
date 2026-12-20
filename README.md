# Battery-Powered Audio Amplifier

# Battery-Powered Audio Amplifier

![Simulation](https://img.shields.io/badge/Simulation-LTspice-darkred)
![PCB Design](https://img.shields.io/badge/PCB_Design-Altium_Designer-goldenrod)
![Fabrication](https://img.shields.io/badge/Fabrication-JLCPCB-blue)
![Testing](https://img.shields.io/badge/Testing-Analog_Discovery_2-green)

I designed and built a single-supply amplifier PCB to drive an 8 Ω speaker from three AA batteries. The op-amp sets the voltage gain, and two complementary Sziklai pairs supply the speaker current. The feedback loop includes the power transistors so the op-amp can correct errors introduced by the output stage.

## Demonstration

https://github.com/user-attachments/assets/0d90f2f0-da28-4df8-adb5-675cfbfe0a35

## Hardware

| Assembled prototype and volume control | Bare PCB, solder side |
| :---: | :---: |
| ![Assembled PCB](media/assembled.webp) | ![Bare PCB](media/pcb-back.webp) |

| Design parameter | Value |
| --- | --- |
| Supply at P2 | 3 × AA, 4.5 V nominal |
| Internal output at idle | Approximately 2.25 V at a 4.5 V supply |
| Closed-loop voltage gain before C3 | 1 at DC, approximately 2 V/V (+6 dB) at midband |
| Speaker at P3 | 8 Ω nominal, rated for 3 W |
| Output coupling | 470 µF, approximately 42 Hz cutoff with an 8 Ω resistive load |

## Schematic

![Single-supply amplifier with input bias, op-amp, complementary Sziklai pairs and feedback from the output before C3](media/schematic.webp)

[Open the full-size schematic](media/schematic.webp)

The schematic shows **U1A as a TLC272CP**. During bench testing I also used an NE5532 and added a 100 nF bypass capacitor. The battery switch and volume potentiometer were part of the physical build. The circuit walkthrough follows the labels in the drawing.

### PCB layout · Rev B

![Rev B layout showing the input at P1, supply at P2 and speaker output at P3](media/layout.webp)

The Rev B layout includes footprints for RE1 and RE2 and four mounting holes. The photos above show an earlier board.


## Design and Fabrication Files

This repository includes the original hardware design files, LTspice simulation and PCB manufacturing outputs.

### Hardware and Simulation

| File | Description | Software |
| --- | --- | --- |
| [AudioAmp.SchDoc](Hardware%20and%20Simulation/AudioAmp.SchDoc) | Complete circuit schematic | Altium Designer |
| [AudioAmp.PcbDoc](Hardware%20and%20Simulation/AudioAmp.PcbDoc) | PCB layout, component placement and routing | Altium Designer |
| [audioamp_sim.asc](Hardware%20and%20Simulation/audioamp_sim.asc) | Circuit simulation and waveform analysis | LTspice |

### Fabrication Outputs

| Folder | Description |
| --- | --- |
| [BOM](Fabrication%20Outputs/BOM/) | Bill of Materials containing component specifications and quantities |
| [Gerber](Fabrication%20Outputs/Gerber/) | PCB manufacturing files containing copper layers, solder masks, silkscreen and board outline |
| [NC Drill](Fabrication%20Outputs/NC%20Drill/) | Drilling coordinates and hole sizes for through-hole components and mounting holes |

The Gerber and NC Drill files are intended to be used together for PCB fabrication. The BOM serves as a reference for component sourcing and assembly.

> **Note:** The fabrication files correspond to the revised PCB design (Rev B), incorporating improvements made following the testing of the initial prototype.


## Why use a separate output stage?

An op-amp has a limited maximum output current. Even a modest voltage swing across a low-impedance speaker can exceed it. For example, treating the speaker as an 8 Ω resistor, a 1 V peak sine wave requires

$$
I_{\mathrm{peak}} = \frac{V_{\mathrm{peak}}}{R_L} = \frac{1\,\mathrm{V}}{8\,\Omega} = 125\,\mathrm{mA}
$$

That exceeds the linear drive capability of the op-amps used here. If the op-amp drove the speaker directly, it would reach its current limit and the output waveform would distort.

The transistor stage lets the op-amp control the voltage while Q5 and Q6 carry most of the load current.

## How the amplifier works

### 1. C1 isolates the source from the DC bias

Audio from **P1** swings above and below the source's ground. With a single battery supply, U1A cannot reproduce the negative half of a ground-centred waveform directly.

**R1 and R2** form a voltage divider that shifts the operating point of the non-inverting input to half the supply.

$$
V_{\mathrm{bias}} = V_{CC}\frac{R_2}{R_1+R_2}
$$

$$
V_{\mathrm{bias}} = 4.5\,\mathrm{V}\frac{15}{15+15} = 2.25\,\mathrm{V}
$$

**C1 (4.7 µF)** sits between P1 and the divider. It charges to the DC difference between the source and the biased input. Once charged, it blocks steady current while passing changes in the audio voltage.

Without C1, a low-impedance source referenced to ground could pull the bias point down and cause one side of the waveform to clip.

For a low-impedance source, C1 sees approximately 15 kΩ in parallel with 15 kΩ, or 7.5 kΩ. The resulting input high-pass cutoff is about 4.5 Hz.

### 2. R3, R4 and C2 set the voltage gain

U1A operates as a non-inverting amplifier.

**R4 (10 kΩ)** returns the output voltage from the junction of Q5 and Q6 to the inverting input. **R3 (10 kΩ)** and **C2 (4.7 µF)** connect that input to ground in series.

- **At DC**, C2 acts as an open circuit. With negligible op-amp input current, there is almost no voltage drop across R4. The inverting input sees the full output voltage, so the loop settles at unity gain. The output rests near 2.25 V.

- **At midband**, C2 has much less impedance than R3. R3 and R4 then feed back half of the AC output. To make that half equal the AC input, the amplifier produces twice the input swing.

$$
A_v \approx 1 + \frac{R_4}{R_3}
$$

$$
A_v = 1 + \frac{10\,\mathrm{k}\Omega}{10\,\mathrm{k}\Omega} = 2
$$

C2 lets the circuit amplify the audio without doubling the DC bias. If R3 went straight to ground, the loop would try to put the idle output at 4.5 V, leaving no room for a positive swing.

### 3. Q1 and Q2 bias the push-pull stage

**Q1 (BC550CG)** and **Q2 (BC560CG)** each have their collector connected to their base. This makes each transistor behave like a diode.

Their emitters meet at the op-amp output, and **R5 and R6 (1 kΩ each)** provide and limit the current through the bias network.

Q1 places the base of Q3 roughly one base-emitter drop above the op-amp output. Q2 places the base of Q4 roughly one drop below it.

The resulting separation of about two junction drops compensates for the voltage needed to turn on the two drivers. The exact drops depend on current and temperature.

Without that separation, one driver could turn off before the other starts conducting. This creates a dead zone near the waveform's midpoint and can produce a notch called **crossover distortion**.

The bias network aims for a small overlap in conduction, characteristic of Class AB operation.

### 4. Two Sziklai pairs drive the speaker in push-pull

<details>
<summary>View the earlier output stage without RE1 and RE2</summary>

![Q1 and Q2 biasing the complementary Q3/Q5 and Q4/Q6 pairs](media/output-stage.webp)

In this version Q5 and Q6 connect directly to the supply rails. The full schematic above shows the 1 Ω emitter resistors added in Rev B.

</details>

A Sziklai pair combines a small driver transistor and a power transistor of opposite polarity. The driver's collector controls the power transistor's base, and the driver's emitter senses the output voltage.

This gives each pair high current gain and local negative feedback.

| Branch | Driver | Power transistor | Current path when active |
| --- | --- | --- | --- |
| Upper, sourcing | Q3, BC550CG (NPN) | Q5, TIP42C (PNP) | VCC → RE1 → Q5 → output |
| Lower, sinking | Q4, BC560CG (PNP) | Q6, TIP41C (NPN) | Output → Q6 → RE2 → ground |

#### Positive half-cycle

As the signal rises, Q3 draws more current from the base of Q5. The PNP power transistor conducts more strongly and raises the output voltage.

As the output rises, Q3's emitter follows it, reducing Q3's base-emitter voltage for a given base drive. This reduces the drive to Q5 as the output catches up.

#### Negative half-cycle

As the signal falls, Q4 supplies more base current to Q6. The NPN power transistor pulls the output down.

As Q4's emitter follows the falling output, its emitter-to-base voltage decreases for a given base drive, reducing the drive to Q6.

#### Why use two Sziklai pairs?

A single pair actively drives current in only one direction. Using both pairs lets the amplifier push current into the load and pull it back out.

The internal output swings above and below 2.25 V. **C3** converts those changes into positive and negative voltages across the ground-referenced speaker.

### 5. RE1 and RE2 limit excess current

**RE1 and RE2 (1 Ω each)** sit in the emitters of the power transistors. They provide another form of local negative feedback, called emitter degeneration.

For example, if Q5's emitter current rises to 100 mA, RE1 drops 100 mV.

$$
V_{RE1} = I_E R_{E1}
$$

$$
V_{RE1} = 0.1 \times 1 = 0.1\,\mathrm{V}
$$

This pulls Q5's emitter 100 mV below VCC, reducing its emitter-to-base voltage for a given base voltage.

In the lower branch, increasing current raises Q6's emitter above ground, reducing its base-emitter voltage. Both effects oppose the original increase in current.

A small idle current through both branches can help the handoff at crossover.

**Excessive simultaneous conduction** creates a direct current path from VCC through RE1, Q5, Q6 and RE2 to ground, even with the speaker disconnected.

The resistors help restrain this current, but cannot guarantee protection against shoot-through. The bias setting and temperature still matter.

A useful bench check is to measure the DC voltage across each resistor with no audio applied. With 1 Ω resistors, every 1 mV corresponds to 1 mA of emitter current. Repeating the measurement after warm-up shows whether the idle current drifts.

### 6. Global feedback corrects output-stage errors

The connection point of **R4** is important. It samples the actual push-pull output **after Q5 and Q6, before C3**.

U1A therefore compares the input with a scaled version of the voltage the transistor stage actually produces.

Suppose the output falls short during the handoff between branches. The voltage at the inverting input falls below the non-inverting input, so U1A raises its drive.

If the output rises too far, U1A reduces its drive.

The waveform at U1A's output can therefore differ from the desired audio waveform as it compensates for transistor nonlinearity.

This correction depends on available loop gain, bandwidth and voltage headroom. It cannot recover a clipped signal or correct attenuation introduced by C3 outside the loop.

### 7. C3 removes the DC offset at the speaker

**C3 (470 µF)** charges to approximately the output bias voltage at idle. Once charged, it blocks steady DC through the speaker.

For example, a 100 mV peak input at 1 kHz gives the following ideal voltages, assuming linear operation.

| Measurement point | Minimum | Idle | Maximum |
| --- | ---: | ---: | ---: |
| U1A non-inverting input | 2.15 V | 2.25 V | 2.35 V |
| Q5/Q6 output before C3 | 2.05 V | 2.25 V | 2.45 V |
| Speaker after C3 | ≈ −0.20 V | 0 V | ≈ +0.20 V |

C3 and the speaker form a high-pass filter. Approximating the speaker as 8 Ω gives

$$
f_c = \frac{1}{2\pi R_L C_3}
$$

$$
f_c = \frac{1}{2\pi(8)(470\times10^{-6})}
\approx 42.3\,\mathrm{Hz}
$$

#### Why is C3 much larger than C1?

Both C1 and C3 serve as coupling capacitors. However, they operate with significantly different load impedances.

The capacitive reactance is given by

$$
X_C = \frac{1}{2\pi fC}
$$

To minimize signal attenuation, the capacitor's reactance should be significantly smaller than the impedance of the load at the frequencies of interest.

Since the speaker has a much lower impedance than the input bias network, a larger capacitance is required to maintain a sufficiently low cutoff frequency.

| Parameter | Input C1 | Output C3 | Hypothetical output |
| --- | ---: | ---: | ---: |
| Resistance | 7.5 kΩ | 8 Ω | 8 Ω |
| Capacitance | 4.7 µF | 470 µF | 4.7 µF |
| Cutoff frequency | 4.5 Hz | 42.3 Hz | 4233 Hz |

Using a 4.7 µF capacitor at the output would severely attenuate the bass and midrange frequencies.

A real speaker's impedance varies with frequency, so the actual bass response will differ from this estimate.

## Debugging the PCB

**C4 (4.7 µF)** decouples the supply across U1A's power pins. It provides a local source of current during rapid changes in load. During testing, I added a 100 nF ceramic capacitor directly across those pins.

On the oscilloscope, the unwanted waveform repeated every **7.5 µs**, or about **133 kHz**.

$$
f = \frac{1}{T} = \frac{1}{7.5\times10^{-6}}
\approx 133\,\mathrm{kHz}
$$

That put it above the audible range, so listening to the speaker alone was a poor way to check stability.

During development, I made several modifications:

- Replaced the TLC272 with an NE5532.
- Reduced the emitter resistors from 10 Ω to 1 Ω.
- Investigated the feedback trace length.
- Added a 100 nF ceramic bypass capacitor directly across the op-amp supply pins.
- Added a potentiometer for volume control.
- Added a physical ON/OFF switch.

The change that cleared the observed oscillation was adding the 100 nF bypass capacitor.

Placing the capacitor directly at the supply pins gives high-frequency current a short path and reduces the effect of supply trace inductance.

On the next PCB revision, I would put the capacitor footprint right beside the op-amp pins.

## Prototype limits

### Supply voltage

[Texas Instruments specifies a minimum total supply of 10 V for the NE5532](https://www.ti.com/product/NE5532).

The three-AA prototype played audio at a nominal 4.5 V, but performance at that voltage is outside the specified operating range.

For a battery-powered revision, I would select an op-amp rated for the full battery voltage range and retest stability.





