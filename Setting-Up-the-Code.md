1. **Download CH340 USB drivers:**  
   - [CH340 driver link here](https://sparks.gogo.co.nz/ch340.html)
   - please not that maybe your esp wil have a cp210 driver instead, just install that one.
   - The driver type depends on the small chip near the usb port on the esp board.

2. **Install drivers** and connect your ESP32 board via USB.

3. **Open Windows Device Manager:**
    - Right click the Windows icon  
      ![image](https://github.com/user-attachments/assets/6019bdc2-e071-4d57-8937-a9393a27cb97)
    - Choose Device Manager  
      ![image](https://github.com/user-attachments/assets/1de04038-150e-40af-8ba3-ef86dca4d41b)

    - Find your “CH340” COM device under Ports (COM & LPT). (For us it is COM3, but for you the number may be different) 
      ![image](https://github.com/user-attachments/assets/55b58ef7-0c26-415d-a2d3-3532c8f96fde)

4. **Download and install Arduino IDE.**  
   Follow Lucas’s video for preparation and board profile setup (use the updated firmware):  
   [Lucas's Arduino Prep Video](https://www.youtube.com/watch?v=2yF-SJcg3zQ)

5. **Compile and program the ESP32.**

6. **Connect the electronics and pair the LeapGlove with Windows via Bluetooth:**
    - Open your PC’s Bluetooth panel and pair with the LeapGlove.
    - Check in device manager which COM# is your esp bluetooth connection:

      ![image](https://github.com/user-attachments/assets/9f4184cc-f68d-4b25-a4c3-11a6e81f580e)
      
    - Update the esp port in the script:
      ![image](https://github.com/user-attachments/assets/d08bcf45-913b-4b04-b0b3-2f612205aaf6)
