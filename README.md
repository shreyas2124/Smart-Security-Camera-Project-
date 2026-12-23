# Smart Security Camera (KiCad PCB Project)

## Project Overview
This project is a battery-powered smart security camera designed for homes that stay empty during daytime working hours. Rather than recording continuously, the hardware stays in low-power standby and captures images only when motion is detected, transmitting them over Wi-Fi to a mobile phone where software handles face recognition and storage. By operating strictly during predefined daytime hours and staying inactive at night, the system avoids unnecessary power drain and keeps the hardware lean.

### Design Thought Process & Key Decisions

**1. Day/Night Operation & Camera Selection**

* Initially considered a night-vision camera to avoid adding an external light-sensing circuit for day/night detection.
* Explored using the ESP32’s internal RTC/timekeeping to run the device on a predefined daytime schedule instead of sensing ambient light.
* **Decision:** Use a standard HD camera (no night vision) with software-based scheduling—reducing component count, PCB complexity, and unnecessary power draw.

**2. Battery & Power Architecture**

* Initially considered a 5V battery setup, then aligned the design to standard **3.7V rechargeable lithium cells** since the ESP32 and camera operate on 3.3V.
* Compared cylindrical **18650 Li-ion** cells (bulky for a slim wall-mounted enclosure) against flat **LiPo pouch** cells (compact and space-efficient).
* **Decision:** Use a **3.7V 5000mAh LiPo battery** with an **onboard USB charging circuit** and **3.3V regulation**—keeping the enclosure compact while providing long runtime and self-contained recharging.

## System Architecture
<img width="633" height="314" alt="Smart Security Camera (1)" src="https://github.com/user-attachments/assets/4a01bf23-5b51-4fd2-8a7d-d41333b22cd2" />

