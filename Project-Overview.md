## Project Overview
<!-- **(TBD)**: Provide a clear overview of your project, including its goals and motivation. Include at least one block diagram showing all hardware components and how they interact. -->
This project implements a lightweight web server with a GUI using Python and HTML, hosted on a Raspberry Pi running a custom Linux image built with Buildroot. The main application is a Pomodoro timer where the user can input timing values through a web interface accessible via the server's local IP address.

The timing value entered is processed by the Python backend and displayed both on the web interface and on an I2C-based character LCD display connected to the Raspberry Pi. The web server is developed using Flask, and the system includes support for I2C communication, GPIO, and Python integration within Buildroot.

The entire Linux system, including required packages and Python dependencies, is cross-compiled and built into a minimal root filesystem using Buildroot, tailored specifically for the target hardware.


![System Diagram](https://github.com/cu-ecen-aeld/final-project-BhaktiRamani/blob/main/Flow_Diagram.png)
---

##  Target Build System
`Buildroot`

---

##  Hardware Platform
<!-- **(TBD)**: Specify the exact hardware you plan to use (e.g., Raspberry Pi Zero, Pi 4, etc.) and how you plan to support it with Buildroot.   -->
<!-- Include documentation links if the board is not already in the list of [Supported Hardware](https://buildroot.org/downloads/manual/manual.html#_supported_boards). -->
- Raspberry Pi 4B from Estore x 2
- 16x2 Display (Personal)
- Buzzer (Personal)
<!-- 
**(TBD)**: Mention how many boards you want to borrow or whether you’ll source them yourself. -->

---

##  Open Source Projects Used
<!-- **(TBD)**: List any open source components you plan to integrate outside of standard Buildroot/Yocto packages. -->
- Flask : https://flask.palletsprojects.com/en/stable/ 
- Gunicorn: https://gunicorn.org/
- Rpi GPIO: https://pypi.org/project/RPi.GPIO/
- Setuptools: https://pypi.org/project/setuptools/
---

##  Previously Discussed Content
<!-- **(TBD)**: Note if you're using any content or components from earlier assignments or lectures.  
Example: `aesdsocket`, `aesdchar`, or others. -->
- Buildroot content discussed in class

---

##  New Content
<!-- **(TBD)**: What new concepts or implementations are being introduced in this project? -->
- Interfacing an I2C-based LCD display
- Integrating Python into a Buildroot environment
- Setting up a web server using Flask or a compatible framework
- Developing a web-based graphical user interface (GUI)
- Controlling a buzzer via GPIO pins

---

##  Shared Material
<!-- **(TBD)**: List any reused material from other coursework or older projects (your own or classmates').
- Not Applicable -->
- Not Applicable

---

##  Source Code Organization
<!-- **(TBD)**: Modify the structure as needed. -->

- [Buildroot repository](https://github.com/cu-ecen-aeld/final-project-krish0706)
- [Hardware Drivers ](https://github.com/BhaktiRamani/Final_Project_Pomodaro_Hardware_Drivers) for Display and Buzzer
- [Python Server](https://github.com/krish0706/final-project-pomodoro-server) using Flask framework

---

##  Group Overview
<!-- *This section is only needed for group projects.* -->
**Team Members**:
- **Krish Shah** – Buildroot, Python Integration, Web server, Web GUI Design
- **Bhakti Ramani** – I2C Display Driver, Buzzer Driver, Display GUI Design
- **Shared Responsiblity** - Integration with Drivers

---

##  Schedule Page
[Schedule Page](https://github.com/users/krish0706/projects/1/views/1?groupedBy%5BcolumnId%5D=181898577)

---

## Extended Goals
- Keypad Integration: Add support for a physical keypad to allow users to set and control the Pomodoro timer directly from the hardware.
- Dual Input Support: Allow users to configure the timer duration through either the web-based GUI or the hardware keypad for greater flexibility.
---

## Student Final Project Demo Videos
- [Krish Shah](https://github.com/cu-ecen-aeld/final-project-BhaktiRamani/wiki/Krish's-Final-Project-Video)
- [Bhakti Ramani](https://github.com/cu-ecen-aeld/final-project-BhaktiRamani/wiki/Bhakti_Ramani_Final_Project_Video)



