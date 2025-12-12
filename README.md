# ESP32-CAM Web Server: Configurable, OTA-Ready, and Smart Home Friendly        
                                                                                
This repository provides a practical, easy-to-modify web server for ESP32-based 
camera modules, especially the popular AI-THINKER ESP32-CAM. It's designed for  
users who want a straightforward webcam solution without unnecessary complexity.
                                                                                
## Why This Repository?                                                         
                                                                                
The official ESP32 camera example from Espressif is focused on face recognition 
and lacks flexibility for general webcam use. This project strips away those    
features and adds practical improvements:                                       
                                                                                
- **Save and restore settings** (via SPIFFS)                                    
- **Control on-board illumination lamps** (with exponential brightness scaling) 
- **Rotate the view in the browser** (since the ESP32 itself cannot rotate      
images)                                                                         
- **Dedicated standalone stream viewer** (clean, resizable, fullscreen-capable) 
- **Over-The-Air (OTA) firmware updates** (for wireless programming)            
- **Configurable defaults** (WiFi, camera name, lamp behavior, etc.)            
                                                                                
## Background: What Situation Does This Fit?                                    
                                                                                
This project is ideal for:                                                      
- **Home security cameras** (simple, low-cost, WiFi-enabled)                    
- **Wildlife monitoring** (battery-friendly, configurable)                      
- **DIY smart home integrations** (API-controlled, OTA-updatable)               
- **Educational projects** (easy to modify, well-documented)                    
                                                                                
Unlike many ESP32-CAM examples, this one avoids hardcoded settings and provides 
a clean way to manage configurations via `myconfig.h`.                          
                                                                                
## Use Cases                                                                    
                                                                                
1. **Quick Deployment**                                                         
   - Flash the firmware, connect to the default Access Point                    
(`ESP32-CAM-CONNECT`), and start streaming.                                     
   - No soldering required for AI-THINKER boards (just a 3.3V serial adapter for
initial programming).                                                           
                                                                                
2. **Permanent Installation**                                                   
   - Configure WiFi, camera name, and lamp behavior in `myconfig.h`.            
   - Use OTA updates to avoid physical access for future changes.               
                                                                                
3. **Automation & Integration**                                                 
   - Control the camera via its HTTP API (e.g., adjust brightness, trigger      
snapshots).                                                                     
   - Embed the stream in other applications (e.g., Home Assistant, custom       
dashboards).                                                                    
                                                                                
## Quick Start                                                                  
                                                                                
1. **Hardware Setup**                                                           
   - Use an AI-THINKER ESP32-CAM (or another supported module).                 
   - Connect a 3.3V serial adapter (e.g., FTDI Friend) for initial programming. 
                                                                                
2. **Software Setup**                                                           
   - Install the [Arduino IDE](https://www.arduino.cc/en/main/software#download)
and the [Espressif Arduino                                                      
core](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.htm
l).                                                                             
   - Select the `ESP32 Dev Module` board and enable PSRAM.                      
                                                                                
3. **Configure**                                                                
   - Copy `myconfig.sample.h` to `myconfig.h` and edit it with your WiFi        
credentials and preferences.                                                    
                                                                                
4. **Flash**                                                                    
   - Hold GPIO0 low during power-up to enter programming mode.                  
   - Upload the sketch via the IDE.                                             
                                                                                
5. **Access**                                                                   
   - Connect to the camera's Access Point or your configured WiFi network.      
   - Open the web interface at the reported IP address.                         
                                                                                
## Detailed Installation and Usage                                              
                                                                                
### Wiring for AI-THINKER Boards                                                
- **RX** (serial adapter) → **TX** (ESP32)                                      
- **TX** (serial adapter) → **RX** (ESP32)                                      
- **GPIO0** → Ground (for programming mode)                                     
- **5V** → ESP32 (power supply)                                                 
                                                                                
### Configuration File (`myconfig.h`)                                           
Define your settings here:                                                      
- WiFi SSID/password (supports multiple networks)                               
- Camera name (`CAM_NAME`)                                                      
- Lamp behavior (`LAMP_DEFAULT`, `LAMP_DISABLE`)                                
- OTA settings (`NO_OTA`, `OTA_PASSWORD`)                                       
- NTP server for time synchronization                                           
                                                                                
### Web Interface                                                               
- **Simple Viewer**: Clean, minimal stream with basic controls.                 
- **Full Controls**: Adjust resolution, brightness, contrast, etc.              
- **Stream Viewer**: Standalone, resizable, fullscreen-capable.                 
- **Info Page**: Debugging details (IP, firmware version, sensor stats).        
                                                                                
### API                                                                         
Send commands directly to the camera (e.g.,                                     
`http://<IP>/control?var=lamp&val=50` to set lamp brightness to 50%).           
                                                                                
## Development Progress                                                         
                                                                                
- **Stable**: Core functionality (streaming, settings, OTA) works reliably.     
- **Tested**: Primarily on AI-THINKER boards with OV2640 sensors.               
- **Known Issues**:                                                             
  - PlatformIO builds may fail (use Arduino IDE).                               
  - Only one stream supported at a time (MJPEG limitation).                     
  - WiFi stability depends on power supply and environment.                     
                                                                                
## What This Repository Does Not Yet Solve                                      
                                                                                
- **Multi-stream support**: The ESP32-CAM can only handle one MJPEG stream at a 
time.                                                                           
- **SD Card Storage**: Not yet implemented (planned for future updates).        
- **Advanced Networking**: No auto-reconnect logic for multiple APs (manual     
config required).                                                               
                                                                                
## Contributing                                                                 
                                                                                
Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for           
guidelines.                                                                     
                                                                                
## License                                                                      
                                                                                
This project is licensed under the **Apache License 2.0**. See                  
[LICENSE](LICENSE) for details.                                                 
