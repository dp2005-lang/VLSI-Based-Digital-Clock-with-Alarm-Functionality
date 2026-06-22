# VLSI-Based-Digital-Clock-with-Alarm-Functionality
# ⏰ VLSI-Based Digital Clock with Alarm Functionality

<p align="center">
  <img src="https://img.shields.io/badge/Domain-VLSI%20%7C%20FPGA-blue" alt="Domain">
  <img src="https://img.shields.io/badge/Language-Verilog%20%2F%20SystemVerilog-orange" alt="Language">
  <img src="https://img.shields.io/badge/Simulation-Google%20Colab-success" alt="Simulation">
  <img src="https://img.shields.io/badge/Visualization-Matplotlib-red" alt="Visualization">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Status">
</p>

<p align="center">
  <b>A virtual FPGA/VLSI digital clock simulation with alarm logic, time counters, rollover verification, seven-segment display modeling, and waveform visualization.</b>
</p>

---

## 📌 Project Overview

This project implements a **VLSI-Based Digital Clock with Alarm Functionality** using Verilog/SystemVerilog concepts.

The design keeps track of time in **HH:MM:SS format**, supports a configurable alarm, and triggers an alarm output when the current time matches the stored alarm time.

The project is designed for both:

1. **FPGA hardware implementation** using an FPGA board, buttons, LEDs, buzzer, and seven-segment display.
2. **Virtual simulation implementation** using Google Colab, Python, Matplotlib, and waveform-style plots.

This makes the project suitable for students who do not have physical FPGA hardware but still want a strong GitHub-ready VLSI project.

---

## 🎯 Problem Statement

Design a digital clock system that can:

* Count seconds from `00` to `59`
* Count minutes from `00` to `59`
* Count hours from `00` to `23`
* Support 24-hour time format
* Store an alarm hour and minute
* Trigger an alarm when the current time matches the alarm time
* Reset the clock safely
* Show output using seven-segment display logic
* Be verified using simulation and waveform analysis

---

## 💡 Solution Approach

The system is divided into multiple RTL blocks:

```text
FPGA Clock Input
        │
        ▼
Clock Divider / Clock Enable
        │
        ▼
Seconds Counter (0–59)
        │
        ▼
Minutes Counter (0–59)
        │
        ▼
Hours Counter (0–23)
        │
        ▼
Alarm Time Register
        │
        ▼
Comparator Logic
        │
        ▼
Alarm Output / LED / Buzzer
        │
        ▼
Seven-Segment Display Driver
```

---

## 🏗️ Project Architecture

```mermaid
flowchart TD
    A[FPGA Board Clock] --> B[Clock Divider / Clock Enable]
    B --> C[Seconds Counter]
    C --> D[Minutes Counter]
    D --> E[Hours Counter]
    E --> F[Current Time HH:MM:SS]

    G[Alarm Hour and Minute Register] --> H[Alarm Comparator]
    F --> H

    H --> I{Alarm Enabled?}
    I -->|Yes and Time Matches| J[Alarm Output]
    J --> K[Buzzer / LED]

    F --> L[Seven Segment Decoder]
    L --> M[7-Segment Display]
```

---

## ⚙️ Features

| Feature              | Description                                 |
| -------------------- | ------------------------------------------- |
| 24-Hour Clock        | Supports time from `00:00:00` to `23:59:59` |
| Seconds Counter      | Counts from `0` to `59`                     |
| Minutes Counter      | Increments after seconds rollover           |
| Hours Counter        | Increments after minutes rollover           |
| Alarm Register       | Stores alarm hour and minute                |
| Alarm Enable         | Allows alarm to be enabled or disabled      |
| Alarm Comparator     | Checks current time against alarm time      |
| Alarm Output         | Activates LED or buzzer output              |
| Seven-Segment Output | Converts digits to display signals          |
| Reset Logic          | Initializes all registers safely            |
| Virtual Simulation   | Uses Python and Matplotlib in Google Colab  |
| FPGA Ready           | Can be synthesized using Vivado/Yosys       |

---

## 🧠 VLSI Concepts Used

| Concept               | Usage in This Project                        |
| --------------------- | -------------------------------------------- |
| Verilog HDL           | RTL design language                          |
| Sequential Logic      | Used for counters and registers              |
| Clock Divider         | Generates slow timing pulses from FPGA clock |
| Clock Enable          | Avoids creating unsafe gated clocks          |
| Counters              | Tracks seconds, minutes, and hours           |
| Registers             | Stores time and alarm values                 |
| Comparator Logic      | Checks alarm match condition                 |
| Reset Logic           | Initializes the system                       |
| Seven-Segment Decoder | Converts digits into segment signals         |
| Multiplexing          | Drives multiple seven-segment digits         |
| Testbench             | Verifies RTL functionality                   |
| Waveform Simulation   | Shows timing and signal behavior             |
| FPGA Synthesis        | Converts RTL into FPGA logic resources       |

---

## 🔢 Counter Design

### Seconds Counter

| Current Value |  Next Value | Carry Output |
| ------------: | ----------: | ------------ |
|       0 to 58 | Current + 1 | 0            |
|            59 |           0 | 1            |

### Minutes Counter

| Current Value |  Next Value | Carry Output |
| ------------: | ----------: | ------------ |
|       0 to 58 | Current + 1 | 0            |
|            59 |           0 | 1            |

### Hours Counter

| Current Value |  Next Value |
| ------------: | ----------: |
|       0 to 22 | Current + 1 |
|            23 |           0 |

---

## ⏰ Alarm Logic

The alarm activates when all the following conditions are true:

```text
Alarm Enable = 1
AND
Current Hour = Alarm Hour
AND
Current Minute = Alarm Minute
AND
Current Second = 0
```

### Alarm Comparison Table

| Alarm Enable | Hour Match | Minute Match | Second = 0 | Alarm Output |
| -----------: | ---------: | -----------: | ---------: | -----------: |
|            0 |          X |            X |          X |            0 |
|            1 |          0 |            X |          X |            0 |
|            1 |          1 |            0 |          X |            0 |
|            1 |          1 |            1 |          0 |            0 |
|            1 |          1 |            1 |          1 |            1 |

---

## 🖥️ Seven-Segment Display Logic

A seven-segment display uses seven LEDs:

```text
 -- a --
|       |
f       b
| -- g -- |
e       c
|       |
 -- d --
```

### Digit-to-Segment Table

| Digit | Segments ON         |
| ----: | ------------------- |
|     0 | a, b, c, d, e, f    |
|     1 | b, c                |
|     2 | a, b, d, e, g       |
|     3 | a, b, c, d, g       |
|     4 | b, c, f, g          |
|     5 | a, c, d, f, g       |
|     6 | a, c, d, e, f, g    |
|     7 | a, b, c             |
|     8 | a, b, c, d, e, f, g |
|     9 | a, b, c, d, f, g    |

---

## 📁 Folder Structure

```text
VLSI-Digital-Clock-Alarm/
│
├── rtl/
│   ├── clk_en.v
│   ├── debounce_sync.v
│   ├── time_core.v
│   ├── alarm_fsm.v
│   ├── buzzer.v
│   ├── seg_mux.v
│   ├── ui_fsm.v
│   └── top.v
│
├── tb/
│   └── clock_tb.v
│
├── constraints/
│   └── clock_constraints.xdc
│
├── simulation/
│   ├── digital_clock_simulation.ipynb
│   └── simulation_output.txt
│
├── waveforms/
│   ├── counter_waveform.png
│   ├── rollover_waveform.png
│   ├── alarm_waveform.png
│   └── seven_segment_waveform.png
│
├── reports/
│   ├── project_report.pdf
│   ├── synthesis_report.txt
│   └── utilization_report.txt
│
├── images/
│   ├── architecture_diagram.png
│   ├── clock_output.png
│   └── github_preview.png
│
├── docs/
│   ├── implementation_steps.md
│   └── interview_questions.md
│
├── scripts/
│   └── synth.ys
│
├── README.md
└── .gitignore
```

---

## 🛠️ Tech Stack

| Category           | Tools                                                                                                                |
| ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| HDL Language       | Verilog / SystemVerilog                                                                                              |
| FPGA Tool          | [Xilinx Vivado](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vivado.html?utm_source=chatgpt.com) |
| Simulation         | ModelSim / Vivado Simulator / EDA Playground                                                                         |
| Virtual Simulation | [Google Colab](https://colab.research.google.com/?utm_source=chatgpt.com)                                            |
| Visualization      | Python + Matplotlib                                                                                                  |
| Synthesis          | [Yosys](https://yosyshq.net/yosys/?utm_source=chatgpt.com)                                                           |
| Version Control    | [GitHub](https://github.com/?utm_source=chatgpt.com)                                                                 |

---

## 🚀 How to Run the Virtual Simulation in Google Colab

### Step 1: Open Google Colab

Open:

[Google Colab](https://colab.research.google.com/?utm_source=chatgpt.com)

### Step 2: Create a New Notebook

Name the notebook:

```text
VLSI_Digital_Clock_Alarm_Simulation.ipynb
```

### Step 3: Install Required Libraries

```python
!pip install matplotlib numpy
```

### Step 4: Run the Simulation Code

The notebook simulates:

* Clock ticks
* Seconds increment
* Minute rollover
* Hour rollover
* Alarm matching
* Alarm output
* Waveform visualization

### Step 5: Save Output Images

The simulation should generate:

```text
counter_waveform.png
rollover_waveform.png
alarm_waveform.png
seven_segment_waveform.png
```

Upload these images to the `waveforms/` folder in the GitHub repository.

---

## 📊 Expected Virtual Output

The Matplotlib waveform should show:

```text
Time ───────────────────────────────────────────────►

Seconds:  58   59   00   01   02
Minutes:  10   10   11   11   11
Hours:    08   08   08   08   08
Alarm:     0    0    1    1    1
```

The alarm output becomes high when the clock reaches the configured alarm time.

---

## 🧪 RTL Simulation Steps

### Using ModelSim

```bash
vlog rtl/*.v
vlog tb/clock_tb.v
vsim clock_tb
run -all
```

### Using Vivado Simulator

1. Create a new Vivado project.
2. Add files from the `rtl/` folder.
3. Add `clock_tb.v` as a simulation source.
4. Select `clock_tb` as the simulation top module.
5. Click **Run Simulation → Run Behavioral Simulation**.
6. Add signals to waveform view.
7. Run simulation.
8. Capture waveform screenshots.

### Using EDA Playground

1. Open [EDA Playground](https://www.edaplayground.com/?utm_source=chatgpt.com).
2. Select Verilog or SystemVerilog.
3. Paste RTL modules into the design file.
4. Paste testbench into the testbench file.
5. Enable waveform generation.
6. Run the simulation.
7. View the generated waveform.

---

## 🧪 Verification Checklist

| Test Case            | Expected Result                        |
| -------------------- | -------------------------------------- |
| Reset Test           | Time resets to `00:00:00`              |
| Seconds Increment    | Seconds increase every 1 Hz tick       |
| Seconds Rollover     | `59 → 00`, minute increments           |
| Minutes Rollover     | `59 → 00`, hour increments             |
| Hours Rollover       | `23 → 00`                              |
| Alarm Disabled       | Alarm output remains `0`               |
| Alarm Enabled        | Alarm output triggers at matching time |
| Alarm Match          | Alarm activates at `HH:MM:00`          |
| Seven-Segment Decode | Correct segment values generated       |
| Buzzer Output        | Buzzer toggles while alarm is active   |

---

## 🧰 FPGA Implementation Steps

### Hardware Requirements

* FPGA board such as AMD Artix-7 / Nexys A7 compatible board
* Push buttons
* Switches
* LEDs
* Four-digit seven-segment display
* Optional piezo buzzer

### Vivado Flow

```text
Create Project
      ↓
Add RTL Files
      ↓
Add Constraint File (.xdc)
      ↓
Run Synthesis
      ↓
Check Utilization Report
      ↓
Run Implementation
      ↓
Generate Bitstream
      ↓
Program FPGA Board
      ↓
Test Clock and Alarm
```

### Suggested FPGA Inputs

| Input        | Purpose                  |
| ------------ | ------------------------ |
| `clk_50m`    | FPGA board clock         |
| `rst_btn`    | Reset button             |
| `btn_mode`   | Change operating mode    |
| `btn_up`     | Increment selected value |
| `btn_down`   | Decrement selected value |
| `btn_alarm`  | Enable or disable alarm  |
| `btn_snooze` | Snooze active alarm      |

### Suggested FPGA Outputs

| Output     | Purpose                       |
| ---------- | ----------------------------- |
| `seg[6:0]` | Seven-segment display signals |
| `an[3:0]`  | Digit enable signals          |
| `colon`    | Time separator                |
| `buzzer`   | Alarm buzzer output           |
| LED        | Optional alarm indicator      |

> If FPGA hardware is unavailable, the Colab waveform screenshots, RTL code, testbench, and Yosys synthesis report can be used as proof of implementation.

---

## 📈 Industry Relevance

This project represents real digital design techniques used in:

| Industry Area         | Use Case                               |
| --------------------- | -------------------------------------- |
| Digital Watches       | Timekeeping and alarms                 |
| Consumer Electronics  | Microwave ovens, clocks, timers        |
| Embedded Systems      | Event scheduling and timed control     |
| Industrial Automation | Machine cycle timers and alarms        |
| IoT Devices           | Local timing and wake-up scheduling    |
| Automotive Systems    | Dashboard clocks and warning alarms    |
| Robotics              | Timed task execution                   |
| FPGA Controllers      | Clock-enable and counter-based control |

The project demonstrates important RTL concepts including **clock enables, counters, registers, comparators, debouncing, multiplexing, verification, and FPGA synthesis**.

---

## 📸 Screenshots Checklist

Upload the following screenshots to GitHub:

* [ ] RTL source code screenshot
* [ ] Clock enable module screenshot
* [ ] Time counter waveform
* [ ] Seconds-to-minutes rollover waveform
* [ ] Minutes-to-hours rollover waveform
* [ ] Alarm match waveform
* [ ] Alarm enable/disable waveform
* [ ] Seven-segment output waveform
* [ ] Google Colab output graph
* [ ] Vivado behavioral simulation screenshot
* [ ] Yosys synthesis log screenshot
* [ ] FPGA utilization report screenshot
* [ ] FPGA board image/video, if hardware is available
* [ ] GitHub repository preview screenshot

---

## 📄 Suggested GitHub Repository Details

### Repository Name

```text
VLSI-Digital-Clock-with-Alarm-FPGA
```

### Repository Description

```text
A VLSI and FPGA-based digital clock with alarm functionality designed using Verilog HDL. Includes clock enable logic, HH:MM:SS counters, alarm comparator, seven-segment display driver, testbench, Yosys synthesis script, and Google Colab waveform simulation.
```

### Suggested GitHub Topics

```text
verilog
systemverilog
vlsi
fpga
digital-clock
alarm-clock
clock-divider
seven-segment-display
vivado
yosys
matplotlib
google-colab
digital-design
rtl-design
```

---

## 🗺️ Development Roadmap

* [x] Design HH:MM:SS counters
* [x] Add clock-enable timing logic
* [x] Add alarm comparator
* [x] Add alarm enable signal
* [x] Add reset logic
* [x] Add seven-segment decoder
* [x] Add testbench
* [x] Add virtual Matplotlib simulation
* [ ] Run Yosys synthesis
* [ ] Add Vivado FPGA constraints
* [ ] Test on FPGA hardware
* [ ] Add stopwatch mode
* [ ] Add date and calendar support
* [ ] Add multiple alarms
* [ ] Add LCD display support

---

## 🎓 Learning Outcomes

After completing this project, you will understand:

* How FPGA clocks are converted into timing pulses
* How digital counters track time
* How rollover logic works
* How registers store alarm time
* How comparator logic triggers outputs
* How seven-segment displays are driven
* How to write Verilog RTL modules
* How to create a testbench
* How to analyze waveform outputs
* How to organize a VLSI project on GitHub

---

## 👩‍💻 Author

**Debankita Panja**
Project Type: VLSI / FPGA / Digital Design
Level: Beginner-Friendly to Intermediate
Platform: Verilog, FPGA Tools, Google Colab

---

## ⭐ Support

If you found this project useful, consider giving the repository a **star ⭐** and feel free to fork it for learning or future improvements.
