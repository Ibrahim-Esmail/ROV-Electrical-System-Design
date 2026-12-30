 # 🌊 ROV Electrical System Design — Hardware Leadership
**Led the design, review and fabrication preparation of an 8-board electronics stack for an underwater ROV (power, control and actuator subsystems).**

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/ae680891-d22c-45fd-a29b-96be39241d64"width="480" >
      <br>
      <strong>Figure 1: System Assembly Render</strong>
      <br>
   </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/c0144e5b-e347-4019-bdcd-2f82b53c6098" width="450" >
      <br>
      <strong>Figure 2: System Exploded Render</strong>
      <br>  
   </td>
  </tr>
</table>




## Table of Contents
 
1. [Summary](#summary)
2. [Project at a Glance](#project-at-a-glance)
3. [My Role & Impact](#my-role--impact)
4. [Board Details & Real Life Photos for PCB](#board-details--real-life-photos-for-pcb)
5. [Notes](#notes)


## Summary


I led the hardware subteam responsible for the electrical system of an underwater ROV. I defined the system-level architecture, planned R&D across the **power**, **control** and **actuator** subsystems, trained team members in PCB design, reviewed and approved their **4-layer** boards, and prepared the manufacturing packages (merged BOMs, Gerbers, manufacturer-capability checks).



## Project at a Glance
| Item | Details |
|------|---------|
| **Project** | ROV electrical system (power, control, actuators) |
| **Organization** | Aquaphoton Academy (student-run robotics team) |
| **Designing Period** | 17 Sep 2026 - 20 Oct 2026 (1 month) |
| **Team size** | 8 hardware members |
| **Boards delivered** | 8 PCBs, all 4-layer |
| **Tools** | Altium Designer, Altium 365 Workspace |
| **Fabrication** | NextPCB  |
|**Supplier**|LCSC|
| **Status** | ✅ Designed · ✅ Assembled · ✅ Tested |



## My Role & Impact
 
| Area | What I did |
|------|-----------|
| **Training** | Trained team members in PCB design, soldering, and guided them through schematic, layout and review cycles |
| **System-level design** | Led the ROV hardware system design and planned R&D initiatives across power, control and actuator subsystems |
| **Workflow management** | Used Altium 365 Workspace to track progress, keep design versions and backups, and run in-context design review comments |
| **Design review** | Reviewed and approved the team's 4-layer PCBs|
| **Fabrication readiness** | Merged each board's BOM  into a master BOM, generated Gerber files and verified every design against the selected manufacturer's capabilities |
| **Inventory management** | Organized the electronic component inventory by procuring storage boxes and developing an Excel-based tracking sheet for component classification and inventory management |
|**Testing and Debugging**| Directed hardware testing, debugging and fault fixing for the ROV electrical systems|




 ##  Board Details & Real Life Photos for PCB


<details open>
<summary><b>1 · BLDC Electronic Speed Controller (ESC)</b></summary>
  
- ARM-based controller for higher computational performance.
- Measures **voltage, current, temperature and RPM**; telemetry is sent to the control board for monitoring and fault detection.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1a2ccf8a-e9b6-41f3-80f0-0a605ad2e1ce"width="40%"/>
</p>
<p align="center"><b>Figure 3: ESC </b></p>
 
</details>
 
<details>
<summary><b>2 · ESC Control Board</b></summary>
 
- Redesigned to improve system organization and handling.
- Manages and monitors **up to four ESCs** at once through an onboard **STM32** microcontroller.
- Copper spacers provide both mechanical mounting and power transmission.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8d5b480a-4ed0-4348-b570-9bada6b04ba3"width="50%"/>
</p>
<p align="center"><b>Figure 4: ESC Control Board </b></p>
 
 
</details>
 
<details>
<summary><b>3 ·ROV Control Unit Board </b></summary>
  
 - Manages motion and processes feedback from the **IMU** and **pressure sensor** using **ESP32**.
 - Communicates with the ESC control boards over **SPI**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/989a979b-15f0-4656-ab9b-2d6d8faa1b10" width="50%"/>
</p>
<p align="center"><b>Figure 5: Control Unit Board </b></p>


 
</details>
 
<details>
<summary><b>4 ·  Directional Control Valve (Solenoid) Driver Unit</b></summary>
  
 - STM32-based; controls the solenoids of the **directional control valves** and several auxiliary actuators.
- Supports **up to 14 DCVs**, DC and stepper motor drivers, power channels for **two high-intensity flashlights**, ADC sensor feedback and a **leakage-sensor** interface.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e4767c52-1c97-4d31-bdd4-59675689945a"width="50%"/>
</p>
<p align="center"><b>Figure 6: DCV Driver Board </b></p>




</details>
 
<details>
<summary><b>5 · DC & Stepper Motor Driver Unit</b></summary>
  
- Dedicated **STM32** microcontroller.
- Controls **2 servo motors, 4 stepper motors and 4 DC motors**.
- Communicates with the DCV unit over **SPI**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/59bd0cf8-be2c-46bd-b53b-b0ede6494e4e" width="50%"/>
</p>
<p align="center"><b>Figure 7: Motor Driver Unit </b></p>


 
</details>
 
<details>
<summary><b>6· Power Distribution Unit </b></summary>
 
- Distributes **12 V and 5 V** rails to the stack (Step down from 48V each buck supplies 5A).
- In the power unit, buck stages are built as **removable modules** to simplify debugging and maintenance, with **voltage and current monitoring** on each converter.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6b26fc3e-f742-465e-ba49-c18692a4787d"width="50%"/>
</p>
<p align="center"><b>Figure 8: Power Distribution Unit </b></p>



</details>

<details>
<summary><b>7 · Custom Adjustable 20A Buck Converter</b></summary>
 
- **Custom-designed adjustable buck converter** (80 V input range, 20 A), developed to replace heavier and more costly off-the-shelf modules.
- **Compact, configurable design** that maximizes internal electrical enclosure space and supports wider voltage ranges.
- **Status:** ongoing R&D. The project continues next season to finalize testing, reliability, enclosure design and system integration.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8285ce6a-498b-4a71-a8ce-32a74c8d3c33"width="40%"/>
</p>
<p align="center"><b>Figure 9: Buck Converter </b></p>

</details>


</details>

<details>
<summary><b>8 ·  Raspberry Pi CM4 Carrier Board</b></summary>
 
- Developed a custom Raspberry Pi Compute Module 4 (CM4) carrier board to replace the commercial Raspberry Pi 4, reducing cost and enabling system-specific integration.
- Integrated USB Type-C power input, USB Type-A peripheral connectivity, CSI camera interface, and Ethernet connectivity, with load-switch and ESD protection. 
- **Status:** ongoing R&D. The project continues next season to finalize testing, reliability, enclosure design and system integration.

<p align="center">
  <img src="https://github.com/user-attachments/assets/15e88745-7860-45f2-9202-337026078103"width="40%"/>
</p>
<p align="center"><b>Figure 10: CM4 Carrier Board </b></p>

</details>


## Notes

- Some PCBs may appear **partially assembled** . The system was engineered for long-term modularity and expansion, providing CAN, SPI, I2C, and UART interfaces, extensive motor-driver capacity, and spare I/O **to accommodate future requirements with minimal hardware redesign**.

- The schematics and PCB layouts are **not included** here because the detailed board designs were created by team members. My contribution was to **lead the hardware design**.
  
