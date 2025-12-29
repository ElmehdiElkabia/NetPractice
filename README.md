*This project has been created as part of the 42 curriculum by eelkabia.*

## Description

NetPractice is a practical networking project designed to introduce the fundamentals of computer networking.  
The objective is to understand how networks operate by configuring IP addresses and ensuring proper communication between devices.

The project consists of **10 networking levels**, each requiring a functional and logically correct network configuration.

## Instructions

### Requirements
- Google Chrome or any Chromium-based browser (recommended)
- NetPractice project files

### How to Run
1. Download and extract the project files.
2. Open `index.html` in your web browser.
3. Enter your 42 login.
4. Fix the network configuration for each level.
5. Use **"Check again"** to validate your setup.
6. Export your configuration using **"Get my config"** after completing each level.

### Submission
- Submit **10 configuration files**
- One file per level
- All files must be located at the **root of the repository**

## Resources

### Networking Concepts Studied
- TCP/IP addressing
- Subnet masks
- Default gateway
- Routers and switches
- OSI Model (7 layers)
- TCP/IP Model (4 layers)
- Classful network addressing
- Network troubleshooting

### OSI Model
1. Physical  
2. Data Link  
3. Network  
4. Transport  
5. Session  
6. Presentation  
7. Application  

### TCP/IP Model
1. Network Interface  
2. Internet  
3. Transport  
4. Application  

### Classful Network Addressing

Classful addressing divides IPv4 addresses into predefined classes based on their first octet.  
Each class has a default subnet mask.

- **Class A**
  - Range: 1.0.0.0 – 126.0.0.0
  - Default Mask: 255.0.0.0 (/8)
  - Large networks

- **Class B**
  - Range: 128.0.0.0 – 191.255.0.0
  - Default Mask: 255.255.0.0 (/16)
  - Medium-sized networks

- **Class C**
  - Range: 192.0.0.0 – 223.255.255.0
  - Default Mask: 255.255.255.0 (/24)
  - Small networks

- **Class D**
  - Range: 224.0.0.0 – 239.255.255.255
  - Used for multicast

- **Class E**
  - Range: 240.0.0.0 – 255.255.255.255
  - Reserved for experimental use

Classful addressing helps understand basic IP structure and default subnet masks, which is essential for NetPractice exercises.

### References
- https://en.wikipedia.org/wiki/OSI_model  
- https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/  
- https://www.geeksforgeeks.org/computer-networks/tcp-ip-model/  
- https://www.geeksforgeeks.org/computer-networks/introduction-to-subnetting/  
- https://en.wikipedia.org/wiki/Classful_network  

### Use of AI
AI was used to:
- Explain networking theory (OSI & TCP/IP models)
- Improve documentation clarity
- Assist in understanding configuration errors
