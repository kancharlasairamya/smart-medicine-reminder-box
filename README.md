# Smart Medicine Box Reminder

An IoT-assisted smart pill box designed to help elderly patients, busy individuals, and caretakers avoid missed medication doses or overdosing through timely reminders and alerts.

## Aim & Problem Statement
Many elderly patients, busy professionals, and individuals with memory challenges miss scheduled medications or struggle with pill confusion, which can slow recovery or risk missed/overdosed intakes. Caretakers also face difficulty tracking whether doses were taken on time. This project designs a low-cost, portable, and accessible smart medicine box integrated with IoT capabilities.

## Design Thinking Approach
- **Empathise:** Identified daily challenges faced by patients and caretakers—forgetfulness, lack of alarms, confusion over scheduled pills, and difficulty tracking adherence.
- **Define:** Established the need for a simple, automated reminder and intake-tracking system tailored for everyday schedules.
- **Ideate:** Planned a multi-compartment box with scheduled time tracking (Arduino + RTC), local visual/audio cues (LEDs, buzzer, display), compartment/switch feedback, and optional IoT alerts (mobile app / SMS / call) when a dose is missed.

## How It Compares to Existing Systems
Compared to systems such as **PillDrill**, **Philips Smart Medicine Dispenser**, and **MedMinder**, this solution focuses on being:
- **Low-cost and accessible**
- **Customizable in alerts**
- **More portable**
- **Easy to use**

## Technologies & Components
- **Microcontrollers / IoT:** Arduino, ESP32
- **Timekeeping:** Real-Time Clock (RTC)
- **Local Alerts & Indicators:** Buzzer, LEDs, Display
- **Input / Sensing:** Switches
- **Notifications (IoT):** Mobile app notifications, SMS, or call alerts
- **Power Supply:** Adapter
