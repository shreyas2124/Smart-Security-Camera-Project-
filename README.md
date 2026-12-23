# Smart-Security-Camera-Project-

* Project Overview - 

   The idea is to develop a battery-powered smart security camera primarily designed for homes where everyone leaves for work during the daytime.

   Instead of continuously recording, the device captures images whenever movement is detected. The captured images are transmitted to a mobile phone over Wi-Fi,
   where software processes them and decides whether they should be retained or discarded.

   The device is designed to operate during predefined daytime hours and remain inactive at night, when family members are typically back home. This helps avoid
   unnecessary operation and conserve battery power.

* Design Thought Process and Decision Making - 

  While brainstorming the hardware architecture, I initially considered using a night-vision camera. My intention was to avoid adding an additional light-sensing
  circuit, such as a light sensor, to detect whether it was daytime or nighttime.

  With a regular HD camera, I would need an additional mechanism to determine the surrounding light conditions if I wanted the device to automatically change its
  operation based on day and night.

  During further research, I explored using the ESP32's internal RTC (Real-Time Clock) capabilities to maintain the current time and control the device based on a
  predefined schedule.

  This led me to reconsider the original hardware architecture. Instead of detecting actual ambient light conditions, the ESP32 could use the current time to
  determine when the device should be active or inactive.
