# Smart Security Camera (KiCad PCB Project)

## Project Overview
This project is a battery-powered smart security camera designed for homes that stay empty during daytime working hours. Rather than recording continuously, the hardware stays in low-power standby and captures images only when motion is detected, transmitting them over Wi-Fi to a mobile phone where software handles face recognition and storage. By operating strictly during predefined daytime hours and staying inactive at night, the system avoids unnecessary power drain and keeps the hardware lean.

## Design Thought Process & Key Decisions

### 1. Operation & Camera Selection
* Initially considered a night-vision camera to avoid adding an external light sensor for day/night switching.
* **Decision:** Use a standard **OV2640 HD camera** (no night vision) and handle daytime-only scheduling via the ESP32’s internal RTC—reducing BOM cost, PCB complexity, and IR LED power draw.

### 2. Battery & Power Architecture
* Shifted from a 5V battery concept to standard **3.7V lithium cells** to match the 3.3V system rails, and chose a flat LiPo pouch over bulky cylindrical 18650 cells for a slimmer wall-mounted enclosure.
* **Decision:** Use a **3.7V 5000mAh LiPo battery** with an onboard **USB-C charging circuit** and **3.3V voltage regulator** for long runtime and self-contained recharging.

### 3. Microcontroller Selection
* Filtered the ESP32 lineup for a pre-certified module with a dedicated DVP camera interface, built-in PSRAM for HD frame buffering, and an onboard PCB antenna (avoiding non-PSRAM variants like `N16` and external-antenna `1U` modules).
* **Decision:** Selected the **ESP32-S3-WROOM-1-N16R8** (16 MB Flash, 8 MB Octal PSRAM) for reliable camera buffering, Wi-Fi transmission, and native USB-C programming without an external USB-to-UART bridge IC.

### 4. Motion Detection & Power Optimization
* Evaluated software-based motion detection using the camera alone to reduce parts, but keeping the MCU and camera awake continuously would drain the battery in 1–2 days; also ruled out microwave radar due to higher standby draw and false triggers through thin walls.
* **Decision:** Added an **AM312 digital PIR sensor** (≤ 15 µA standby, simple 3-pin interface) to keep the ESP32-S3 in Deep Sleep and wake it only when human movement is detected.

### 5. Battery Monitoring & Bring-Up
* Because the 3.3V regulator masks battery drain and a full 4.2V LiPo exceeds the ESP32-S3’s 3.3V GPIO limit, direct battery sensing is unsafe.
* **Decision:** Added a series resistor **voltage divider** (two 100 kΩ resistors + 100 nF filter capacitor) to an **ADC1** pin to safely monitor battery levels and drive the low-battery Red LED, alongside **BOOT/RESET** buttons and native **USB-C (`D+`/`D-`)** for clean firmware flashing.


## System Architecture
<img width="633" height="314" alt="Smart Security Camera (1)" src="https://github.com/user-attachments/assets/4a01bf23-5b51-4fd2-8a7d-d41333b22cd2" />

