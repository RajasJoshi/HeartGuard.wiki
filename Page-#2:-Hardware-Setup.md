This section details the hardware components used in the HeartGuard Lite system, including specifications and setup instructions.

* **Raspberry Pi**
  * **Role:** The central processing unit for data acquisition, analysis, and potential display/alert features.
* **ECG Sensor** AD8232
  * **Role:** Capture electrical signals from the heart.
* **Heart Rate Monitor** MAX30102
  * **Role:** Provides supplemental heart rate data to complement ECG readings.
* **Analog-to-Digital Converter (ADC)** ADS1115
  * **Role:** Converts analog ECG signals into digital data the Raspberry Pi can process.
* **Other Components:**
  * **Power supply** (3A current rated)
  * **Breadboard**
  * **Jumper cables**

## Disclaimer
When using this product, the device MUST be completely ELECTRICALLY ISOLATED from the mains.
This includes:
- Not ethernet connections
- No displays connected to the pi
- No mains power connected to the pi
- Only a 3A rated powerbank should be used

This is to avoid any possible electrocution during the ECG reading


**Instructions**

1. **Electrode Placement:** The closer to the heart the pads are, the better the measurement. The cables are color coded to help identify proper placement as shown in the table based on Einthoven's triangle. The sensors can be placed on the forearms and leg as shown on the diagram on the left. Or they can be placed on the chest near the arms and above the right, lower abdomen (i.e. just above the right hip) as shown on the diagram on the right.

| Cable Color | Signal      |
|-------------|-------------|
| Black       | RA (Right Arm) |
| Blue        | LA (Left Arm)  |
| Red         | RL (Right Leg) |

Place ECG electrodes on the user according to image shown below:
![Electrode Connection Diagram](body.png)

2. **Hardware Connections:**
    * Connect ECG electrodes to the input of the ADC.
    * Connect PPG sensor to the Raspberry Pi according to its documentation.
    * Connect ADC to the Raspberry Pi's designated pins as per the diagram below.
![Hardware Connection Diagram](RTE_sch.png)
The above diagram illustrates the connections between the various hardware components used in the HeartGuard project.

3. **Power On:**  Connect the power bank to the Raspberry Pi.
