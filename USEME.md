 UART Packet Parser Using C

 Project Overview
This project implements a basic UART Packet Parser using the C programming language.

It processes simulated UART packet data, identifies packet fields, and validates the received checksum.

 Features
- Start byte detection
- Packet length validation
- Command and data extraction
- XOR checksum calculation
- End byte validation
- Valid and invalid packet detection

 Technologies Used
- C Programming
- Dev-C++
- GCC Compiler

 Packet Structure
| Field | Value |
|---|---|
| Start Byte | 0xAA |
| Length | 0x02 |
| Command | 0x01 |
| Data | 0x05 |
| Checksum | 0x06 |
| End Byte | 0x55 |

 Expected Output
VALID PACKET

Packet received successfully!

 Author
Nivethitha B
