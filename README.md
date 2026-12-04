<img width="522" height="302" alt="image" src="https://github.com/user-attachments/assets/7512ff33-c63c-41e8-8c9e-53feea088890" /># EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:Megala M S** | | **Reg. No.:212225040230** | |
|---|---|---|---|
| **Date:06/11/2026** | | **Batch / Section:B.E-CSE** | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1280" height="512" alt="WhatsApp Image 2026-12-04 at 6 40 31 PM" src="https://github.com/user-attachments/assets/edd885cd-2476-44fb-9ce1-ab03b813d08f" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1280" height="477" alt="WhatsApp Image 2026-12-04 at 6 40 43 PM" src="https://github.com/user-attachments/assets/2bf20af9-1456-4ca6-b12a-9cb2dafd4a22" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="934" height="484" alt="WhatsApp Image 2026-12-04 at 6 42 27 PM" src="https://github.com/user-attachments/assets/d43467c7-eb2c-41da-a45f-159543bdc752" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1074" height="450" alt="WhatsApp Image 2026-12-04 at 6 39 34 PM (1)" src="https://github.com/user-attachments/assets/90bf389f-d383-4a2a-92fb-e1cc03ed2c28" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="520" height="300" alt="image" src="https://github.com/user-attachments/assets/3bbdf5db-1242-4c25-abb3-dbbd164e2277" />

<img width="525" height="305" alt="image" src="https://github.com/user-attachments/assets/89cf6ccb-6bac-4eed-a02b-16221fde044c" />

**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform
<img width="520" height="302" alt="image" src="https://github.com/user-attachments/assets/b15c273f-fcdb-4c94-b921-17f8db2af845" />
<img width="522" height="311" alt="image" src="https://github.com/user-attachments/assets/dc097cd8-a831-4e93-a6fa-d2d161df4c1c" />
<img width="1074" height="534" alt="WhatsApp Image 2026-12-04 at 6 39 34 PM (2)" src="https://github.com/user-attachments/assets/93cea067-c2ad-4b40-ab49-2d7c9d7b31c9" />

**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="522" height="307" alt="image" src="https://github.com/user-attachments/assets/7dd768db-34b8-4ac7-b88e-5ff2fc7ca73e" />
<img width="522" height="307" alt="image" src="https://github.com/user-attachments/assets/229236fa-5c3e-43f9-aa83-c47904e54345" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="523" height="272" alt="image" src="https://github.com/user-attachments/assets/47eeb371-6c99-4665-b32d-4f6e2fb85647" />
<img width="521" height="305" alt="image" src="https://github.com/user-attachments/assets/84640da7-7e35-4783-9657-0d1b1f3d82b7" />
<img width="1074" height="450" alt="WhatsApp Image 2026-12-04 at 6 39 34 PM (1)" src="https://github.com/user-attachments/assets/c064eb48-168a-4b44-9081-f789ca260245" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
