# 🗳️ SecureBallot: RFID-Based Secure Electronic Voting System
<h3 align="center">
  An Embedded Voting System Prototype Engineered with ARM7 LPC2148 and Embedded C
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-SECURE%20BALLOT-007BFF?style=for-the-badge&labelColor=555555">
  <img src="https://img.shields.io/badge/PLATFORM-LPC2148%20ARM7-0099CC?style=for-the-badge&labelColor=555555">
  <img src="https://img.shields.io/badge/PROTOCOL-I2C%20%7C%20UART-EF3340?style=for-the-badge&labelColor=555555">
  <img src="https://img.shields.io/badge/LANGUAGE-EMBEDDED%20C-00CC33?style=for-the-badge&labelColor=555555">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/IDE-KEIL%20UVISION-F47721?style=for-the-badge&labelColor=555555">
  <img src="https://img.shields.io/badge/MEMORY-AT24C256%20EEPROM-8A2BE2?style=for-the-badge&labelColor=555555">
  <img src="https://img.shields.io/badge/STATUS-COMPLETE-00CC33?style=for-the-badge&labelColor=555555">
</p>

#
## 📌**Project Overview**

**Secure Ballot** is a real-time embedded Electronic Voting Machine (EVM) developed using the **NXP LPC2148 ARM7TDMI-S microcontroller** and Embedded C. It is designed to provide a secure, reliable, and organized electronic voting process.

The system integrates RFID-based voter identification, matrix keypad-based PIN verification, I²C interfaced external EEPROM for non-volatile data storage, RTC-based election schedule management, and a 20×4 LCD dashboard for system interaction and status display.

It supports separate operating modes for **Election Officers** and **Voters**, providing features such as voter registration and management, authentication, election schedule configuration, candidate selection, and one-vote-per-voter enforcement.

Additional features include vote storage, real-time vote counting, tie detection, and CSV-based audit logging to maintain voting records and improve transparency.
#
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 3 11 48 AM" src="https://github.com/user-attachments/assets/4d50a21c-019e-4668-b943-a72cf4ba1593" />


#
## 🏗️ **System Architecture**
The LPC2148 acts as the main controller and interfaces with the RFID reader, LCD, keypad, RTC, EEPROM, and UART monitoring interface.

```text
                  ┌───────────────────────┐
                  │      POWER SUPPLY     │
                  └───────────┬───────────┘
                              │
                              ▼
 ┌──────────────┐    ┌───────────────────────┐      ┌──────────────┐
 │ EM-18 RFID   │──▶│                        │◀──  │  4×4 MATRIX  │
 │ Reader       │    │      LPC2148 ARM7     │      │   KEYPAD     │
 │   UART1      │    │                       │      │    GPIO      │
 └──────────────┘    │       60 MHz          │      └──────────────┘
                     │     Embedded C        │
 ┌──────────────┐    │                       │      ┌──────────────┐
 │ AT24C256     │◀─▶│   MAIN CONTROLLER     │ ◀─▶ │ RTC MODULE   │
 │ EEPROM       │    │                       │      │  Election    │
 │   I²C0       │    └──────────┬────────────┘      │  Schedule    │
 └──────────────┘               │                   └──────────────┘
                                │
                    ┌───────────┴──────────┐
                    │                      │
                    ▼                      ▼
             ┌──────────────┐       ┌──────────────┐
             │   20×4 LCD   │       │   UART0 /    │
             │  Dashboard   │       │   MAX232     │
             └──────────────┘       └──────┬───────┘
                                           │
                                           ▼
                                   ┌──────────────┐
                                   │ PC MONITORING│
                                   │ Serial Logs  │
                                   └──────────────┘

                    ┌───────────────────────┐
                    │  VOTING OPERATIONS    │
                    └───────────┬───────────┘
                                │
                  ┌─────────────┴─────────────┐
                  │                           │
                  ▼                           ▼
          ┌───────────────┐           ┌───────────────┐
          │  OFFICER MODE │           │   VOTER MODE  │
          └───────┬───────┘           └───────┬───────┘
                  │                           │
                  ▼                           ▼
          ┌───────────────┐           ┌───────────────┐
          │ Manage Voters │           │ Authenticate  │
          │ Set Election  │           │ Select Party  │
          │ View Results  │           │ Confirm Vote  │
          │ Reset Election│           │ Store Vote    │
          │ Change PIN    │           │ Update Status │
          └───────────────┘           └───────────────┘
```
#


<h2>🚀 Key Features</h2>

<h3>👮 Officer Interface (Administrative Mode)</h3>
<ul>
  <li>🔐 <b>Officer Authentication:</b> Verify officer identity using an RFID card and password.</li>
  <li>👥 <b>Voter Management:</b> Add, manage, and deactivate voter records.</li>
  <li>⏱️ <b>Election Time Management:</b> Configure election timing.</li>
  <li>📊 <b>Result Display:</b> Display candidate vote counts and election results.</li>
  <li>🧹 <b>Election Reset:</b> Reset voting information for a new election.</li>
  <li>🔑 <b>Password Management:</b> Change officer authentication password.</li>
</ul>

<h3>🗳️ Voter Interface (Polling Mode)</h3>
<ul>
  <li>🪪 <b>RFID Identification:</b> Identify voters using the EM-18 RFID reader.</li>
  <li>🛑 <b>Duplicate Voting Prevention:</b> Prevent registered voters from voting more than once.</li>
  <li>🔐 <b>Password Verification:</b> Authenticate voters using their PIN.</li>
  <li>🗳️ <b>Candidate Selection:</b> Select a party or candidate through the keypad.</li>
  <li>✅ <b>Vote Confirmation:</b> Confirm the selected candidate before recording the vote.</li>
  <li>💾 <b>Vote Storage:</b> Store vote counts and voting status in external EEPROM.</li>
</ul>

<h3>⚙️ Embedded Systems Integration</h3>
<ul>
  <li>📡 <b>UART Communication:</b> UART1 for RFID reception and UART0 for debugging.</li>
  <li>💾 <b>I2C Communication:</b> Interface with external AT24C256 EEPROM.</li>
  <li>🖥️ <b>LCD Interface:</b> Display authentication messages, menus, and results.</li>
  <li>⌨️ <b>Keypad Interface:</b> Handle password entry and menu selection.</li>
</ul>

#
## 🚦 System Security & State Logic
```text

Voter Authentication State                 System Action & Response

──────────────────────────────────────     ──────────────────────────────────────────────────
RFID Card Scanned                     →    Read 10-Byte Card ID via UART1
Card Found in EEPROM                  →    Check Active Flag (+0x0F)
Active Flag == 0x00 (Inactive)        →    🔴 Display "VOTER INACTIVE" & Reject
Active Flag == 0x01 (Active)          →    Check Voted Flag (+0x0E)
Voted Flag == 0x01 (Already Voted)    →    🔴 Display "ALREADY VOTED" & Reject
Voted Flag == 0x00 (Not Voted)        →    🟡 Prompt for 4-Digit Voter PIN
PIN Correct                           →    🟢 Grant Ballot Access → Record Vote → Mark Flag
```

#
## **🔧 Hardware Components**

| **No.** | **Component** | **Model / Specification** | **Purpose** |
|:---:|:---|:---|:---|
| 1 | Microcontroller | NXP LPC2148 ARM7 | Core processing and peripheral orchestration |
| 2 | RFID Reader | EM-18 | Officer and voter RFID tag scanning |
| 3 | RFID Cards | RFID Tags/Cards | Used to identify registered voters and verify their identity during the authentication process. |
| 4 | External Memory | AT24C256 EEPROM | Persistent storage for records, flags, and vote counts|
| 5 | LCD | 20×4 LCD | Interactive menus, status prompts, and result display |
| 6 | Keypad | 4×4 Matrix Keypad | Password entry, menu navigation, and candidate selection |
| 7 | Power Supply | Regulated DC Supply | Provides stable and regulated power to the microcontroller and other hardware components, ensuring reliable system operation. |

#
## 📍 **LPC2148 Pin Configuration**

| **Function** | **LPC2148 Pin(s)** | **Notes** |
|:---|:---:|:---|
| LCD Data D0–D7 | P1.24 – P1.31 | 8-bit mode |
| LCD RS / EN | P0.16 / P0.17 | RW tied to GND |
| Keypad Rows (Outputs) | P1.16 – P1.19 | Driven low one at a time |
| Keypad Columns (Inputs) | P1.20 – P1.23 | Pull-ups; read for key press |
| UART0 TxD0 / RxD0 | P0.0 / P0.1 | Log to PC via MAX232; also ISP port |
| UART1 TxD1 / RxD1 | P0.8 / P0.9 | RFID reader DOUT connected to RxD1 |
| I²C0 SCL / SDA | P0.2 / P0.3 | AT24C256 with 4.7 kΩ pull-ups |
| Buzzer | P0.14 | Note: P0.14 is also the ISP-entry pin |

#

## 🗃️ EEPROM Voter Record Structure

Each voter record occupies **20 bytes** in the AT24C256 external EEPROM.

| **Record Offset** | **Size (Bytes)** | **Stored Information** |
|:---:|:---:|:---|
| `0x00` | 10 | Voter RFID Tag ID |
| `0x0A` | 4 | Voter 4-Digit Password PIN |
| `0x0E` | 1 | Voting-Status Flag (`0x00`: Not Voted, `0x01`: Voted) |
| `0x0F` | 1 | Active Status Flag (`0x01`: Active, `0x00`: Removed) |
| `0x10` | 4 | Reserved / Future Metadata |

**Total Record Size: 20 Bytes**

#
## 💻 Software & Development Tools

| **Tool / Software** | **Purpose / Details** |
|:---|:---|
| **IDE** | Keil µVision 4 / 5 (ARM-MDK) |
| **Compiler** | Keil ARM C Compiler |
| **Microcontroller** | NXP LPC2148 (ARM7TDMI-S @ 60 MHz) |
| **Simulation Tool** | Proteus VSM (Simulation & Circuit Verification) |
| **Flash Tool** | Flash Magic (UART0 ISP Flashing) |
| **Programming Language** | Embedded C |

#
## 👮 **Officer Authentication & Menu Flow**


```text
Officer RFID Card
        |
        v
Receive RFID Data (UART1)
        |
        v
Verify Officer RFID
        |
        v
Enter Officer Password
        |
        v
Officer Menu
   |       |       |       |       |
   v       v       v       v       v
Manage  Set Time  View   Reset   Change
Voters           Result Election Password
```
#
## 🗳️ Voter Authentication & Voting Flow
### 🗳️ **Voter Menu**
<img width="771" height="718" alt="WhatsApp Image 2026-12-19 at 3 10 49 AM" src="https://github.com/user-attachments/assets/df9bb74f-8556-433a-ab22-28f3188a2b49" />


```text
Voter RFID Card
        |
        v
Receive and Identify Card (UART1)
        |
        v
Find Voter Record in EEPROM
        |
        v
Check Active Status
        |
        v
Check Voting Status
        |
        v
Enter Voter Password
        |
        v
Voter Menu
        |
        v
Select Party / Candidate
        |
        v
Confirm Vote
        |
        v
Increment Party Count in EEPROM
        |
        v
Mark Voter as Already Voted
```

#

### **🏆 Election Results**

<img width="1053" height="720" alt="election_results-1" src="https://github.com/user-attachments/assets/2dd54d9e-e716-4e5b-90fd-45a4309ff9ae" />


#
## 🧪 **Suggested Test Cases**

- ✔️ **Officer Authentication:** Test login using valid and invalid Officer RFID cards and passwords. Verify that only authorized officers can access the Officer menu.
- ✔️ **Duplicate Voting Prevention:** Cast a vote using a registered voter's RFID card, then scan the same card again. Verify that the system rejects the second voting attempt.
- ✔️ **Voter Deactivation:** Deactivate a voter record through the Officer menu and attempt to vote using that RFID card. Verify that access is denied.
- ✔️ **Incorrect Credentials:** Enter incorrect PINs during voter and officer authentication. Verify that access is denied and check the configured retry or lockout behavior.
- ✔️ **Vote Counting & Tie Detection:** Cast equal votes for two candidates and inspect the Officer results screen to verify the tie detection output.
- ✔️ **Power Cycle Persistence:** Restart the system during an election and verify that previously stored vote counts and voter voting-status flags remain intact in EEPROM.

#
## 🚀 **Future Improvements**

- 🔐 **Secure PIN Storage:** Implement cryptographic hashing for voter PINs before storing them in EEPROM instead of keeping them in plaintext.
- 🧾 **Enhanced Audit Trail:** Maintain a detailed audit log of voter and officer activities with RTC timestamps, using suitable encryption to protect sensitive records.
- 🔋 **Power-Loss Resilience:** Implement atomic, double-buffered EEPROM write operations with data validation and recovery mechanisms to reduce the risk of data corruption during unexpected power loss.
- 🌐 **Wireless Monitoring Dashboard:** Integrate an ESP32 module through UART to transmit live election status to a remote monitoring dashboard.

#
## 🎓 **Learning Outcomes**
- 🛠️ ARM7 LPC2148 hardware peripheral configuration (UART, I²C, RTC, GPIO).
- 💾 Low-level I²C protocol handling for external serial EEPROM read/write routines.
- 📊 Multi-role state machine design for secure embedded applications.
- 📡 Serial interrupt-driven data acquisition via RFID readers.
- 🖥️ Modular Embedded C system development and debugging.

#
## 👨‍💻 Author
**Kalluri Anjanee Durga**

**Electrical and Electronics Engineering**
- **GitHub:** https://github.com/durgakalluri08

#
<p align="center">
  <b>Developed using  ARM7 -LPC2148 and Embedded C</b>
</p>
