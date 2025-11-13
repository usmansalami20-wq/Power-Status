# Power-Status
A simple website that shows the real-time electricity status at home using green (ON) and red (OFF) indicators.
# Home Power Status Monitor

## Description
A simple website that shows the real-time electricity status at home using green (ON) and red (OFF) indicators. This project is designed for areas with unstable power supply, such as Nigeria, to help homeowners remotely know when electricity is available.

## Features
- Live power status indicator (green = ON, red = OFF)
- Mobile-friendly design
- Toggle button for demo/testing purposes
- Ready for live updates using Firebase or other database solutions

## Technical Explanation
This project consists of three main parts:

1. **Frontend (Website)**
   - Built using HTML, CSS, and JavaScript.
   - Shows a large circular indicator that changes color based on power status.
   - Includes a demo toggle button to simulate power ON/OFF.

2. **Backend (Optional for Live Updates)**
   - Can use Firebase Realtime Database or any cloud database.
   - The device at home (e.g., ESP8266, ESP32, or Raspberry Pi) detects power status and updates the database.
   - The website listens to database changes and updates the indicator in real time.

3. **Hardware (Optional for Full Implementation)**
   - Microcontroller with Wi-Fi to detect home power status.
   - Sends status (ON/OFF) to the backend.

## Installation & Usage
1. Clone the repository or download the HTML file.
2. Open `index.html` in any modern web browser.
3. For live updates, configure Firebase and connect your device to the database.

## Pitch for Investors / Partners
Electricity instability is a major challenge in Nigeria and many other regions. This project provides a **simple, practical solution** for homeowners and small businesses to monitor power availability remotely. By combining affordable IoT devices with a user-friendly web interface, this solution has potential for:

- Subscription-based monitoring services
- Expansion to multiple homes or businesses
- Mobile app integration
- Integration with smart home devices

Investing in this project can address a widespread real-world problem while opening doors for **smart home adoption and tech-based solutions in emerging markets**.
