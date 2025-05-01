# 🍅 Pomodoro Timer Web Server on Raspberry Pi
## Overview
This project implements a lightweight web server with a graphical user interface (GUI) using Python and HTML, hosted on a Raspberry Pi running a custom Linux image built with Buildroot. The main application is a **Pomodoro timer** that allows users to input timing values (focus and break intervals) through a web interface accessible via the server’s local IP address.

The backend, written in Python, processes these inputs and synchronizes the countdown display on both the web page and a physical I2C-based character LCD connected to the Raspberry Pi. The system also includes **audio and visual alerts**, **persistent state tracking**, and **mobile-friendly web access**. The entire system is cross-compiled and packaged into a custom minimal Linux image using Buildroot.

---


## Video Outline

- **[Video](https://drive.google.com/drive/u/1/folders/1R1rlsMUouoPrAAz4pZu3w_ACvo1z-meq?dmr=1&ec=wgc-drive-globalnav-goto)**

- **Project Overview** – Demo the Pomodoro timer, explain features and tech stack (Python, Flask, LCD, Buzzer, Buildroot).  
- **Hardware & Drivers** – Show the Raspberry Pi setup, LCD wiring, buzzer, and explain custom I2C driver code.  
- **Integration & Testing** – Demonstrate how the integration and testing of hardware was done with Raspberry Pi and Buildroot  
- **Buildroot Deployment** – Show how the system runs on a minimal Buildroot image with all components integrated.


## Challenges 

### 1. Switching I2C Driver Late in Development
Initially, the LCD driver was implemented using the `RPi.lcd` Python library, which worked fine on Raspberry Pi OS but failed in the Buildroot environment due to missing dependencies and lack of compatibility.

**Solution:**  
A custom I2C driver was developed using low-level `write_byte` and `read_byte` APIs to send commands and data directly over the I2C bus. This new driver was integrated into the Buildroot-based system and successfully communicated with the character LCD.

---

### 2. LCD Not Detected on Raspberry Pi
The I2C-based character LCD was not being detected reliably when connected to the Raspberry Pi, which led to delays in integration and testing.

**Solution:**  
Issues related to hardware connections, device tree configuration, and I2C address mismatches were systematically debugged. After confirming proper hardware setup and kernel I2C support in Buildroot, the LCD became detectable.

---

### 3. Timing Issues in LCD Communication
Even after successful detection, the display occasionally showed corrupted characters or behaved inconsistently. This was due to subtle **timing violations** in the I2C communication — commands were being sent too quickly without proper delays, which some LCD controllers couldn't handle.

**Solution:**  
Delays were added between certain I2C transactions and command sequences, and the driver logic was carefully revised to comply with the LCD’s timing requirements. These changes stabilized the display output.

---


##  Lessons Learned

### 1. Working with Raspberry Pi Hardware  
This project gave me hands-on experience with the **Raspberry Pi 4B**, including booting it with custom Linux images, configuring peripherals, and using its **GPIO** pins effectively. I became familiar with its flexibility and how it can serve as a powerful embedded system platform.

---

### 2. Python for Embedded Hardware  
I learned to use **Python not just for scripting**, but also for controlling hardware. This included working with libraries like `RPi.GPIO` and interacting with I2C devices, as well as debugging hardware timing issues using Python.

---

### 3. Custom Linux Systems with Buildroot  
This was my first in-depth exposure to **Buildroot**, and I learned how to:
- Configure a minimal Linux distribution
- Add Python packages and scripts
- Enable I2C and GPIO kernel modules
- Cross-compile and flash an image for the target

---

### 4. Web and Hardware Integration  
Combining **web development (Flask, HTML/CSS)** with hardware control was a major learning experience. I learned how to create a responsive web interface and synchronize it with real-time hardware feedback.

---


## Features

- ⏱️ Customizable focus and break intervals via web GUI  
- 🔊 Audio alerts for:
  - System start
  - Focus start
  - Break start  
- 🎨 Visual feedback:
  - GUI color changes depending on timer state
  - LCD shows current mode and remaining time  
- ✅ Persistent timer: state is preserved during operation  
- ⏯️ Start, Pause, and Reset controls  
- 📱 Web interface works seamlessly on both laptops and smartphones  
- 💡 Compatible with Raspberry Pi OS and custom Buildroot images  

---

## Hardware Requirements

| Component       | Description                        |
|----------------|------------------------------------|
| **Board**       | Raspberry Pi 4B                   |
| **Display**     | I2C-based 16x2 Character LCD (e.g., with PCF8574) |
| **Buzzer**      | Active Piezo Buzzer (GPIO-driven) |
| **Optional**    | Breadboard, jumper wires          |

---

## Software Dependencies

### Python Libraries
- `Flask` – for the web server
- `RPi.GPIO` – for GPIO control (buzzer)
- `fcntl` and `os` – for system operations

### Buildroot Configuration
- Custom `defconfig` including:
  - Python interpreter
  - Required Python packages
  - I2C and GPIO kernel support
  - BusyBox and minimal root filesystem

### System Notes
- Timer logic and web server run at boot as a system service
- Web server binds to local IP address and displays it on the LCD at startup

---

## System Architecture

```
┌────────────┐        Web Browser (Laptop / Phone)
│  User      │  <--->  Web Interface (Flask + HTML/CSS)
└────────────┘
                     ↓
            ┌────────────────────┐
            │  Python Backend    │
            │  - Timer Logic     │
            │  - I2C Display     │
            │  - GPIO Buzzer     │
            └────────────────────┘
                     ↓
       ┌────────────┴─────────────┐
       │ Raspberry Pi 4B (Buildroot OS) │
       └─────────────────────────┘
                     ↓
      ┌────────────┐      ┌────────────┐
      │ I2C LCD    │      │ Piezo Buzzer │
      └────────────┘      └────────────┘
```

---

## How to Build

### 1. **Buildroot Setup**
- Clone the Buildroot repo:  
  ```bash
  git clone https://github.com/buildroot/buildroot
  cd buildroot
  ```
- Apply your custom `defconfig` for Raspberry Pi 4B
- Add Python scripts and HTML files to `target/` directory
- Enable required Python packages via menuconfig:
  ```
  make menuconfig
  ```
  - Target packages → Python → python3, flask, etc.
- Build the system:
  ```
  make
  ```

### 2. **Flashing the Image**
- Flash the generated `.img` file to SD card:
  ```bash
  sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M status=progress
  ```

---

## How to Use

1. Power up the Raspberry Pi with the prepared SD card.
2. The LCD will display the local IP address (e.g., `192.168.0.101`)
3. On your phone or PC, open a browser and go to that IP address.
4. Set your desired **Focus** and **Break** durations.
5. Use **Start**, **Pause**, and **Reset** buttons to control the timer.
6. Watch countdown updates live on both the web page and LCD.
7. Audio and visual cues will indicate each mode change.

---

## Future Improvements

- Save timer presets or user profiles
- Add dark mode / theme options
- Add support for remote logging or reporting (e.g., log completed sessions)
- Optional integration with physical buttons for offline control
- Touchscreen display support for full physical interaction

---

