# 3-Bit Flash ADC Digital Thermometer 🌡️⚡

### Discrete Hardware Component Architecture, Signal Conditioning Op-Amp Matrix, and Priority Encoding

**Course:** CSE350: Electronic Circuit Simulation / Digital Electronics — BRAC University  
**Authors:** Bishal Golder, Md. Sayor Hasan, Sheikh Mehjabin Tabassum

---

## 📝 Project Overview

This project presents the design and physical prototyping of a high-speed **3-Bit Flash Analog-to-Digital Converter (ADC) Digital Thermometer** constructed entirely from discrete integrated circuits.

The system measures real-world ambient temperatures from **0°C to 80°C** using an analog **LM35 temperature sensor**. The sensor’s small millivolt-level voltage variations are amplified and fed into a parallel comparator network and priority encoder, producing a real-time **3-bit active-HIGH binary output** displayed through an LED array.

---

# ⚙️ System Architecture & Engineering Theory

The hardware infrastructure is divided into four major signal-processing stages that convert continuous analog temperature variations into discrete digital output levels.

```text
┌─────────────────┐     ┌───────────────────────┐     ┌────────────────────┐     ┌──────────────────┐
│  LM35 Sensor    │ ──> │ LM358 Operational Amp │ ──> │ LM339 Comparator   │ ──> │ 74LS148 Priority │ ──> 3-Bit LED
│  (10 mV/°C out) │     │ (0-0.8V scaled to 5V) │     │ Ladder (8 Levels)  │     │ Encoder & Invert │     Display
└─────────────────┘     └───────────────────────┘     └────────────────────┘     └──────────────────┘
```

## 🌡️ Temperature Sensing

The LM35 precision temperature sensor outputs a highly linear analog voltage proportional to temperature changes at a scale of:

```text
10 mV/°C
```

To cover a measurement range of:

```text
0°C → 80°C
```

the sensor produces an analog voltage range of:

```text
0V → 0.8V
```

---

## 🔊 Signal Amplification

Because the raw sensor output spans only `0.8V`, it is too small for stable multi-level comparator operation.

An **LM358 Operational Amplifier** is therefore used to amplify the signal into a clean:

```text
0V → 5V
```

range suitable for TTL logic and comparator threshold detection.

---

## ⚡ Flash Conversion Comparator Ladder

The amplified analog signal is fed into a parallel **LM339 comparator array**.

A precision resistor ladder generates sequential reference voltages for each comparator. As the input voltage exceeds these thresholds, the comparators switch states simultaneously, forming a thermometer-code style output.

This architecture enables extremely fast analog-to-digital conversion because all comparisons occur in parallel.

---

## 🔢 Digital Priority Encoding

The comparator outputs are connected to a **74LS148 8-to-3 Priority Encoder**.

Since the **74LS148** operates using **active-LOW logic**, while the **LM339 comparators** generate active-HIGH outputs, a **74LS04 Hex Inverter** stage is inserted both before and after the encoder to maintain active-HIGH system consistency.

---

## 🗺️ Circuit Schematic Blueprint

The entire circuit was first modeled and validated using the **Proteus Simulation Framework** to verify:

- Op-amp gain calculations
- Comparator threshold switching
- Encoder logic correctness
- Stable digital output behavior

before proceeding to physical breadboard implementation.

---

## 📊 Quantization Calibration Mapping

The continuous analog temperature range is divided into **8 discrete quantization levels**.

| Temperature Range (°C) | LM35 Output (V) | Active Comparator | 3-Bit Output |
|------------------------|----------------|-------------------|--------------|
| 0 – 10  | 0.0 – 0.1 | None | 000 |
| 10 – 20 | 0.1 – 0.2 | C1 | 001 |
| 20 – 30 | 0.2 – 0.3 | C2 | 010 |
| 30 – 40 | 0.3 – 0.4 | C3 | 011 |
| 40 – 50 | 0.4 – 0.5 | C4 | 100 |
| 50 – 60 | 0.5 – 0.6 | C5 | 101 |
| 60 – 70 | 0.6 – 0.7 | C6 | 110 |
| 70 – 80 | 0.7 – 0.8 | C7 | 111 |

---

## 📸 Physical Implementation & Verification

The breadboard prototype was physically assembled and tested under real ambient conditions.

### ✅ Live State Validation

During testing, the circuit successfully measured a room temperature of approximately:

```text
30°C
```

The signal propagated correctly through:

- LM35 sensor
- LM358 amplifier
- LM339 comparator ladder
- 74LS148 priority encoder

The LED output displayed:

```text
011
```

which perfectly matches the expected quantization range for `30°C – 40°C`.

---

# 🛠️ Hardware Debugging & Engineering Challenges

## 1️⃣ Custom Resistor Network Design

Exact resistor values such as:

```text
21Ω
4kΩ
```

were not commercially available during implementation.

Equivalent resistances were therefore synthesized using carefully calculated series resistor combinations to preserve precise calibration and amplifier gain.

---

## 2️⃣ Power Rail & Continuity Stabilization

Initial testing revealed unstable voltage delivery caused by:

- Faulty jumper wires
- Breadboard contact resistance
- Weak power rail continuity

The issue was solved by:

- Rewiring the power distribution network
- Performing continuity diagnostics using a digital multimeter
- Replacing damaged jumper connections
- Adding `220Ω` current-limiting resistors for safer operation

---

## 3️⃣ Encoder Logic Saturation Issue

During early testing, the LED display remained permanently locked at:

```text
111
```

The issue originated from logic incompatibility between:

- LM339 active-HIGH outputs
- 74LS148 active-LOW inputs

This was resolved by integrating **74LS04 Hex Inverters** before and after the priority encoder, restoring proper logic translation and stable binary encoding.

---

# 🧱 Bill of Materials (BOM)

| Component | Description |
|------------|-------------|
| LM35 | Precision Temperature Sensor |
| LM358 | Dual Operational Amplifier |
| LM339 | Quad Voltage Comparator |
| 74LS148 | 8-to-3 Priority Encoder |
| 74LS04 | Hex Inverter IC |
| 7805 | 5V Voltage Regulator |
| 9V Battery | Power Supply |
| 220Ω Resistors | Current Limiting |
| Breadboard | Prototype Platform |
| Jumper Wires | Interconnections |

---

# 🚀 Key Features

- Fully hardware-based Flash ADC implementation
- Real-time temperature quantization
- High-speed parallel comparator architecture
- Active-HIGH binary LED display
- Discrete IC-based design without microcontrollers
- Physically validated breadboard prototype

---

# 📚 Educational Value

This project demonstrates practical implementation of:

- Flash ADC architecture
- Comparator ladder networks
- Operational amplifier signal conditioning
- Priority encoding logic
- Active-LOW ↔ Active-HIGH signal conversion
- Real-world analog-to-digital interfacing

It bridges theoretical digital electronics with hands-on circuit engineering and hardware debugging experience.