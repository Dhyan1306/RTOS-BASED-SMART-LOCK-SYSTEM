# RTOS-BASED-SMART-LOCK-SYSTEM.

🔐 ESP32 FreeRTOS Smart Lock
A smart lock system built using ESP32 and FreeRTOS that supports RFID cards, keypad PIN authentication, and an admin override button. The system controls a servo lock, provides visual and audio feedback through LEDs and a buzzer, and displays real-time status information on an OLED screen.
Features

- RFID-based access control
- Keypad PIN authentication
- Admin override button
- Automatic relocking after unlock timeout
- Lockout protection after multiple failed attempts
- OLED status and access summary display
- Red/Green LED lock indicators
- Buzzer notifications
- Access logging with last 10 events stored in memory
- Real-time diagnostics and system monitoring
FreeRTOS Architecture
The project uses multiple FreeRTOS tasks to separate system functions:

- Input Task
- RFID Task
- Keypad Task
- Security Task
- Lock Task
- Log Task
- Display Task
- Diagnostics Task
Queues, mutexes, semaphores, and software timers are used for safe communication between tasks.
Hardware Used

- ESP32 Dev Module
- RC522 RFID Reader
- 4x4 Matrix Keypad
- SSD1306 OLED Display
- Servo Motor
- Buzzer
- Red and Green LEDs
- Push Buttons
Security Features

- RFID and PIN validation
- Failed attempt tracking
- System lockout after repeated failures
- Admin override access
- Automatic relocking
