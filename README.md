# Objective 
## Problem Statement / Motivation
- High private vehicle ownership in urban centers causes significant traffic congestion.
- Drivers in cities spend excessive time searching for available parking.
-   Waste fuel
-   Increase carbon emissions
- Excessive searching for parking contributes to local traffic congestion.
- Private, controlled environments face challenges with unauthorized access.
- These environments require accurate, real-time data to optimize parking space usage.

## Core Purpose
- Deliver functional, secure, and reliable Proof-of-Concept to tackle resource optimization and security challenges
- Demonstrates a viable solution for enhancing operational efficiency and bolstering data/physical security

## Chosen IoT Application
- Smart Parking System (SPARK)
- Managed, controlled-access environments, such as a corporate or resident parking facility
- Designed to leverage IoT technology -> Deliver high-accuracy, real-time occupancy data, secure RFID-based access control, and automated entry/exit actuation.
- Robust data security and system reliability

## System Functionality and Benefits
- **Real-Time Occupancy Tracking**: Utilizes dual IR sensors (positioned at entry and exit) to dynamically count vehicles and instantly update the LCD display with current parking availability.
- **Automated Access Control:** Authenticates vehicles via RFID scan, which triggers the servo motor gate to open immediately upon successful verification.
- **Secure Web Dashboard:** Hosts a real-time HTML monitoring dashboard directly on the ESP32, protected by username/password authentication to prevent unauthorized access.
- **HTTP Communication:** Operates using the HTTP protocol to ensure reliable data transmission between the hardware components and the user interface.

---

# Hardware 
**Microcontroller**
- Esp32 Dev Module
- Expansion Board (ESP32 I/O Shield)

**Sensors** 
- IR Obstacle Sensor
- RFID Reader

**Actuator**
- Analog Micro Servo 9g (3V - 6V)
- 16x2 I2C LCD Display

## Hardware quantity and usage
| No | Component Name                | Quantity | Usage                                                                                        |
| -- | ----------------------------- | -------- | -------------------------------------------------------------------------------------------- |
| 1  | ESP32 Dev Module              | 1        | Main controller that runs the system, reads sensors, controls the gate and connects to Wi-Fi |
| 2  | ESP32 Baseboard               | 1        | Gives stable power and makes it easier to connect wires and components                       |
| 3  | IR Sensor                     | 2        | Detects cars entering and leaving the Spark parking area                                     |
| 4  | MFRC522 RFID Module           | 1        | Reads RFID cards to check if access is allowed                                               |
| 5  | Analog Micro Servo 9g (3V-6V) | 1        | Opens and closes the Spark parking gate                                                      |
| 6  | 16x2 I2C LCD                  | 1        | Show Spark parking available slots and gate status                                           |
| 7  | Jumpwires                     | 24       | Connects all the components together                                                         |

## Spark Circuit
![The circuit of the hardware](Hardware_Circuit.png)

## System Architecture
The Smart Parking System is built using a modular Four-Layer IoT Model. This approach decouples physical hardware interactions from high-level application logic to ensure scalability, maintainability, and security. The system operates on a Client-Server architecture where the ESP32 microcontroller functions as the web server and the central processing unit, while the user’s device acts as the client.

## System Architecture Diagram
The following diagram illustrates the interactions between the physical components, the network stack, and the application interface across the four defined layers.

![The diagram for the system architecture](System_Architecture.png)

### Perception Layer
In this layer, the system serves as the bridge between the physical parking environment and the digital controller. An ESP32 Dev Module was selected for its dual-core processing capabilities and integrated Wi-Fi stack, eliminating the need for external network shields.The IR Beam Sensors located at entry and exit points, act as binary interrupts to detect vehicle presence. An MFRC522 module communicates via the SPI protocol (MISO, MOSI, SCK, SS) to read unique card UIDs for access validation. For actuation, a servo motor is driven by a PWM( Pulse Width Modulation) signal on Pin 25 to rotate the barrier arm between 0° (Open) and 90° (Closed). On the other hand, A LCD utilizes the I2C bus (SDA, SDL) as feedback to display real- time slot availability.

### Network Layer
This layer facilitates data transmission between the embedded controller and the end-user. The ESP32 operates in Station Mode(STA), connecting to a local Wi-Fi infrastructure using 2.4GHz band. The system relies on TCP/IP for reliable packet delivery and utilizes HTTP(Hypertext Transfer Protocol) to host a lightweight web server. Data is exchanged using JSON (JavaScript Object Notation). This format allows structured data such as gate status and occupancy counts to be transmitted between the microcontroller and the web client  to minimize network overhead.

### Application Layer
The Application Layer serves as the system’s logic core, encompassing embedded firmware and a client-side interface. On the backend, C++ program manages the parking state machine, enforcing rules such as preventing entry when the slots full and auto-closing the gate using non-blocking times. Critical data, specifically the occupied slot count, is persisted in EEPROM memory to ensure data integrity during power failures. On the frontend, the user interacts with a responsive HTML/JavaScript dashboard. This interface implements AJAX Short-Polling, automatically fetching data from the server every 1,000 milliseconds. This design ensures the dashboard reflects live status changes dynamically without requiring the user to manually reload the page.

### Security Layer
Given the vulnerability of standard HTTP connections, a security layer was implemented to prevent unauthorized monitoring or control. The system employs HTTP Basic Authentication, which intercepts all incoming requests to the web server. Whether a user attempts to view the main dashboard or access the raw data API, the server verifies the provided credentials against admin data stored in the firmware.

## Data Flow Architecture
The data flow within the system follows a cyclical Request-Response pattern:
1. A vehicle passes the IR Sensor or scans an RFID tag. The Perception Layer triggers an interrupt in the ESP32.
2. The ESP32 validates the signal by checking if the RFID UID matches . If valid, it updates the occupancy counts in memory.
3. The application logic triggers the servo to open and updates gateStatus to “Open”.
4. The Security Layer validates the request headers.
5. The ESP32 constructs a JSON payload containing the new sensor states and sends it back via the Network Layer.
6. The dashboard parses the JSON and dynamically updates the elements such as changing the text from “Available: 4” to “Available: 3”), completing the feedback loop.

---

# Security Implementation

## Data Security
- **HTTP Basic Authentication:** Dashboard is protected by a username and password
- **Protected Endpoints:** API restrictions ensure unauthorized users on the same Wi-Fi cannot query the system or toggle the gate

## Physical Security
- ** RFID Access Control: **Validates scanned UIDs against a firmware-stored Whitelist
- ** Logic Flow: ** Unauthorized cards trigger an “Access Denied” state and prevent the Servo Motor from activating.

---

# Testing evidence and results

Hardware: ESP32 Dev Module, MFRC522 RFID Reader, IR Sensors, Servo Motor, LCD Display (I2C).
Software: Arduino IDE (C++), Web Dashboard (HTML/CSS/JS with AJAX polling).
Network: Local Wi-Fi Network (HTTP over TCP/IP).

| Test Case Category        | Test Case Description     | Action / Input                                                        | Expected Behavior                                                                                                                                 | Observed Result (Video Evidence)                                                                          | Status |
| ------------------------- | ------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------ |
| Access Control (Security) | Verify Authorized Entry   | User scans a registered RFID card at the entry reader.                | 1\. Servo motor activates (Gate opens).

<br>

2\. LCD displays "Welcome" or entry allowed message.

<br>

3\. Dashboard updates occupancy count. | Pass

<br>

The servo arm lifted immediately upon scanning. The LCD displayed confirmation.               | ✅ PASS |
| Access Control (Security) | Verify Unauthorized Entry | User scans an unregistered/invalid RFID card.                         | 1\. Servo motor remains idle (Gate stays closed).

<br>

2\. LCD displays "Access Denied".

<br>

3\. Dashboard status remains unchanged.         | Pass

Gate remained closed. LCD explicitly showed the "Access Denied" message.                            | ✅ PASS |
| Data Integrity            | Occupancy Counting Logic  | A vehicle enters the parking slot after successful authentication.    | The system increments the "Occupied" count and decrements the "Available" count.                                                                  | Pass

Dashboard counter changed from "Occupied 3" to "Occupied 4". "Available" count dropped from 1 to 0. | ✅ PASS |
| User Interface (UI)       | Real-Time Dashboard Sync  | Trigger a valid entry event while the dashboard is open in a browser. | The dashboard UI updates colors and text without a manual page refresh (via AJAX).                                                                | Pass

The specific slot indicator turned from Green (Free) to Red (Occupied) instantly upon entry.        | ✅ PASS |
| Hardware Output           | Physical Feedback (LCD)   | Interact with the system using RFID cards.                            | LCD provides readable, immediate text feedback for both valid and invalid attempts.                                                               | Pass

The LCD text was clear and updated in sync with the card scans.                                     | ✅ PASS |
| System Logic              | Full Capacity Handling    | Dashboard indicates "Occupied 4 out of 4" (Full Capacity).            | System correctly identifies zero availability.                                                                                                    | Pass

The dashboard correctly displayed "Available: 0" once the 4th car entered.                          | ✅ PASS |

The SPARK Smart Parking System successfully passed all functional tests during the prototype demonstration.

1. **Latency: **The communication between the ESP32 and the Web Dashboard showed negligible latency, with status updates appearing near-instantly (verified via AJAX polling intervals).
2. **Security:** The system correctly rejected unauthorized RFID UIDs, validating the whitelist logic implemented in the C++ firmware.
3. **Reliability: **The servo motor barrier operated consistently in coordination with the authentication logic.
