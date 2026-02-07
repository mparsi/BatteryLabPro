# 🔋 BatteryLab Pro v2.0
## Professional Battery Monitoring & Health Analysis System

### 🚀 Features
- **Multi-Channel Monitoring** (up to 8 channels simultaneously)
- **Real-time Current Measurement** with HW-525/ACS758 sensors
- **Battery Health Analysis** (SOH, capacity fade, internal resistance)
- **Professional Report Generation** (PDF, HTML, Excel, CSV)
- **Cloud Integration** (Google Sheets, ThingSpeak)
- **Alert System** (Email, SMS, Desktop notifications)
- **Interactive Charts** with zoom/pan/scale controls
- **Automatic Data Logging** with backup system

### 🛠️ Hardware Requirements
1. Arduino Uno/Nano/Mega
2. HW-525 Current Sensor Module (ACS758 based)
3. Computer with Windows/Linux/Mac
4. USB cable for Arduino connection
5. (Optional) Multiple sensors for multi-channel setup

### 📦 Installation

#### Arduino Setup:
1. Connect HW-525 to Arduino:
   - VCC → 5V
   - GND → GND
   - OUT → A0 (A1, A2, etc. for multi-channel)
2. Upload the appropriate Arduino sketch

#### Python Setup:
```bash
# Install required packages
pip install -r requirements.txt

# Run the application
python main.py
