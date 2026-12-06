

# Design and Simulation of a Five-Transistor Operational Transconductance Amplifier (5T OTA)
### Kindly go through the uploaded document in the repository page
<p align="center">
  <b>Analog Integrated Circuit Design | CMOS Analog Design</b>
</p>

## 📌 Project Overview

This project focuses on the design and simulation of a **Five-Transistor Operational Transconductance Amplifier (5T OTA)** using 90 nm CMOS technology.

The OTA consists of an NMOS differential input pair, a PMOS current-mirror active load, and an NMOS tail-current source. The design is implemented and characterized using Cadence Virtuoso.

The primary objective is to investigate the performance of a compact, low-power analog building block through DC, AC, transient, stability, and power analysis.

## 🛠️ Design Environment

| Parameter | Specification |
|---|---|
| Technology | GPDK 90 nm CMOS |
| EDA Tool | Cadence Virtuoso |
| Simulation Engine | Cadence Spectre |
| Supply Voltage | 1.8 V |
| Load Capacitance | 10 pF |
| Initial Tail Current Target | 50 µA |

## 🔬 Circuit Architecture

The 5T OTA consists of the following transistor configuration:

| Transistor | Type | Function |
|---|---|---|
| M1 | NMOS | Differential input transistor |
| M2 | NMOS | Differential input transistor |
| M3 | PMOS | Current-mirror active load |
| M4 | PMOS | Current-mirror active load |
| M5 | NMOS | Tail-current source |
| M6 | NMOS | External bias-current generation |

**Note:** M6 belongs to the external bias circuit and is not part of the five-transistor OTA core.

### Operating Principle

- M1 and M2 form the differential input pair.
- M3 and M4 provide the PMOS current-mirror active load.
- M5 establishes the tail current.
- The differential input voltage produces a corresponding change in branch currents.
- The current mirror converts the differential current into a single-ended output response.

For small differential input signals:

\[
i_o \approx g_m v_{id}
\]

## 📐 Transistor Sizing

The transistor dimensions used in the design are:

| Transistor | Type | Width (W) | Length (L) |
|---|---|---:|---:|
| M1 | NMOS | 1 µm | 1 µm |
| M2 | NMOS | 1 µm | 1 µm |
| M3 | PMOS | 12 µm | 1 µm |
| M4 | PMOS | 12 µm | 1 µm |
| M5 | NMOS | 5.52 µm | 1 µm |
| M6 | NMOS | 5.52 µm | 1 µm |

## 🎯 Design Specifications

| Parameter | Target |
|---|---:|
| Supply Voltage | 1.8 V |
| DC Gain | ≥ 40 dB |
| Gain Bandwidth | ≥ 5 MHz |
| Load Capacitance | 10 pF |
| Slew Rate | 5 V/µs |
| Input Common-Mode Range | 0.8–1.6 V |
| Power Consumption | ≤ 0.3 mW |
| Phase Margin | ≥ 60° |

## 📊 Simulation Results

The following results were obtained from the Cadence Virtuoso simulations.

| Parameter | Target | Simulated Result |
|---|---:|---:|
| Supply Voltage | 1.8 V | 1.8 V |
| DC Gain | ≥ 40 dB | 42.8 dB |
| Unity-Gain Frequency | ≥ 5 MHz | ~7 MHz |
| Phase Margin | ≥ 60° | ~91° |
| Power Consumption | ≤ 0.3 mW | ~0.115 mW |
| Slew Rate | 5 V/µs | Reported as 4.6 V* |
| Input Common-Mode Range | 0.8–1.6 V | Not yet verified |

*The report records a slew-rate result of 4.6 V, but the rate unit and measurement need further verification.*

### Key Observations

- Achieved a simulated DC gain of approximately 42.8 dB.
- Obtained a unity-gain frequency of approximately 7 MHz.
- Achieved a phase margin of approximately 91° under the reported simulation conditions.
- Measured power consumption of approximately 0.115 mW.
- Further verification is required for the input common-mode range and slew rate.

## 🧪 Simulation Methodology

The following analyses were performed using Cadence Virtuoso and Spectre:

**1. DC Operating Point Analysis**
- Verified transistor operating regions.
- Analysed branch currents and terminal voltages.
- Checked bias conditions and quiescent output voltage.

**2. AC Analysis**
- Evaluated low-frequency voltage gain.
- Extracted unity-gain frequency.
- Studied the frequency response.

**3. Phase Margin Analysis**
- Evaluated phase response.
- Examined stability characteristics under the simulated conditions.

**4. Transient Analysis**
- Observed output response to input excitation.
- Investigated large-signal behaviour.
- Evaluated slew-rate performance.

**5. Power Analysis**
- Measured DC power consumption.
- Evaluated power efficiency under the specified supply conditions.

## 📷 Simulation Waveforms

Add your actual Cadence Virtuoso simulation screenshots in this section.

Suggested repository structure:

```text
5T-OTA/
│
├── README.md
│
├── Circuit/
│   └── 5T_OTA_Schematic.png
│
├── Simulation_Results/
│   ├── DC_Operating_Point.png
│   ├── AC_Response.png
│   ├── Phase_Margin.png
│   ├── Transient_Response.png
│   └── Power_Analysis.png
│
└── Documentation/
    └── 5T_OTA_Design_Report.pdf
```

## 🚀 Future Improvements

- Optimize transistor dimensions for improved DC gain.
- Investigate the trade-off between power consumption and bandwidth.
- Improve slew-rate performance.
- Verify the input common-mode range through DC sweeps.
- Perform PVT and Monte Carlo analysis.
- Investigate layout implementation and post-layout performance.

## 📚 Key Learning Outcomes

Through this project, I explored:

- CMOS differential amplifier design.
- PMOS current-mirror active loads.
- MOSFET biasing and operating regions.
- Transistor sizing and current calculations.
- Small-signal gain and frequency response.
- Phase margin and stability analysis.
- Power and transient characterization.


## 👨‍💻 Author

**Yuvaraj Dhayal D**

M.Tech – VLSI Design  
VIT Vellore

**Technical Interests:**
- Analog IC Design
- Mixed-Signal IC Design
- RFIC Design
- CMOS Circuit Design

🔗 [GitHub Profile](https://github.com/yugsdhdsj256753)

---

⭐ If you find this project interesting, feel free to star the repository and follow my GitHub profile for more analog and mixed-signal IC design projects.
