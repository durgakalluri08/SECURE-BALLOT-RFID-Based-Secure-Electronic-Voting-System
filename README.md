# 🗳️ SecureBallot: RFID-Based Secure Electronic Voting System
**An Embedded Voting System Prototype Engineered with ARM7 LPC2148 and Embedded C**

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

**Secure Ballot** is a real-time embedded Electronic Voting Machine (EVM) designed to secure, automate, and simplify the electoral process.

Built using the **NXP LPC2148 ARM7TDMI-S microcontroller**, it integrates RFID card authentication, matrix keypad-based PIN verification, I²C external EEPROM storage, RTC-based voting schedule control, and an LCD dashboard interface.

The system provides separate operating modes for **Election Officers** and **Voters**, supporting voter registration, authentication, election management, and one-vote-per-voter enforcement. It also includes vote storage, real-time vote counting, tie detection, and CSV-based audit logging to maintain accurate voting records and improve transparency and reliability.
#
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 3 11 48 AM" src="https://github.com/user-attachments/assets/4d50a21c-019e-4668-b943-a72cf4ba1593" />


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

## 📍 LPC2148 Pin Configuration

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
## 💻 Software & Development Tools

| **Tool / Software** | **Purpose / Details** |
|:---|:---|
| **IDE** | Keil µVision 4 / 5 (ARM-MDK) |
| **Compiler** | Keil ARM C Compiler |
| **Microcontroller** | NXP LPC2148 (ARM7TDMI-S @ 60 MHz) |
| **Simulation Tool** | Proteus VSM (Simulation & Circuit Verification) |
| **Flash Tool** | Flash Magic (UART0 ISP Flashing) |
| **Programming Language** | Embedded C |
