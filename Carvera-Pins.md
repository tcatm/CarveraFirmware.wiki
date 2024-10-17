### **Table of Pins Sorted by Module/Function**

#### **Stepper Motors**

##### **Alpha/X Axis Stepper**

| **Pin Number(s)** | **Pin Name**             | **Description**                                            | **M-code(s) and Function** |
|-------------------|--------------------------|------------------------------------------------------------|----------------------------|
| 1.28              | (`alpha_step_pin`)       | Alpha/X axis stepper **step** signal                       |                            |
| 1.29              | (`alpha_dir_pin`)        | Alpha/X axis stepper **direction** signal                  |                            |
| nc                | (`alpha_en_pin`)         | Alpha/X axis stepper **enable** pin (not connected)        |                            |
| 0.1!^             | (`alpha_motor_alarm_pin`)| Alpha/X motor **alarm** input (inverted, pull-up enabled)  |                            |

##### **Beta/Y Axis Stepper**

| **Pin Number(s)** | **Pin Name**             | **Description**                                            | **M-code(s) and Function** |
|-------------------|--------------------------|------------------------------------------------------------|----------------------------|
| 1.26              | (`beta_step_pin`)        | Beta/Y axis stepper **step** signal                        |                            |
| 1.27              | (`beta_dir_pin`)         | Beta/Y axis stepper **direction** signal                   |                            |
| nc                | (`beta_en_pin`)          | Beta/Y axis stepper **enable** pin (not connected)         |                            |
| 0.0!^             | (`beta_motor_alarm_pin`) | Beta/Y motor **alarm** input (inverted, pull-up enabled)   |                            |

##### **Gamma/Z Axis Stepper**

| **Pin Number(s)** | **Pin Name**             | **Description**                                            | **M-code(s) and Function** |
|-------------------|--------------------------|------------------------------------------------------------|----------------------------|
| 1.24              | (`gamma_step_pin`)       | Gamma/Z axis stepper **step** signal                       |                            |
| 1.25              | (`gamma_dir_pin`)        | Gamma/Z axis stepper **direction** signal                  |                            |
| nc                | (`gamma_en_pin`)         | Gamma/Z axis stepper **enable** pin (not connected)        |                            |
| 3.25!^            | (`gamma_motor_alarm_pin`)| Gamma/Z motor **alarm** input (inverted, pull-up enabled)  |                            |

##### **Delta/A Axis Stepper**

| **Pin Number(s)** | **Pin Name**             | **Description**                                            | **M-code(s) and Function** |
|-------------------|--------------------------|------------------------------------------------------------|----------------------------|
| 1.18              | (`delta_step_pin`)       | Delta/A axis stepper **step** signal                       |                            |
| 1.20!             | (`delta_dir_pin`)        | Delta/A axis stepper **direction** signal (inverted)       |                            |
| 3.26              | (`delta_en_pin`)         | Delta/A axis stepper **enable** pin                        |                            |

##### **Epsilon/B Axis Stepper**

| **Pin Number(s)** | **Pin Name**             | **Description**                                            | **M-code(s) and Function** |
|-------------------|--------------------------|------------------------------------------------------------|----------------------------|
| 1.21              | (`epsilon_step_pin`)     | Epsilon/B axis stepper **step** signal                     |                            |
| 1.23              | (`epsilon_dir_pin`)      | Epsilon/B axis stepper **direction** signal                |                            |
| 1.30              | (`epsilon_en_pin`)       | Epsilon/B axis stepper **enable** pin                      |                            |

---

#### **Endstops and Sensors**

##### **Alpha/X Axis Endstops**

| **Pin Number(s)** | **Pin Name**             | **Description**                           | **M-code(s) and Function** |
|-------------------|--------------------------|-------------------------------------------|----------------------------|
| 0.24^             | (`alpha_min_endstop`)    | Alpha/X axis **min endstop** input (pull-up enabled)  |                            |
| 0.25^             | (`alpha_max_endstop`)    | Alpha/X axis **max endstop** input (pull-up enabled)  |                            |

##### **Beta/Y Axis Endstops**

| **Pin Number(s)** | **Pin Name**             | **Description**                           | **M-code(s) and Function** |
|-------------------|--------------------------|-------------------------------------------|----------------------------|
| 1.1^              | (`beta_min_endstop`)     | Beta/Y axis **min endstop** input (pull-up enabled)   |                            |
| 1.4^              | (`beta_max_endstop`)     | Beta/Y axis **max endstop** input (pull-up enabled)   |                            |

##### **Gamma/Z Axis Endstop**

| **Pin Number(s)** | **Pin Name**             | **Description**                           | **M-code(s) and Function** |
|-------------------|--------------------------|-------------------------------------------|----------------------------|
| 1.8^              | (`gamma_max_endstop`)    | Gamma/Z axis **max endstop** input (pull-up enabled) |                            |

##### **Cover Endstop**

| **Pin Number(s)** | **Pin Name**             | **Description**                                             | **M-code(s) and Function** |
|-------------------|--------------------------|-------------------------------------------------------------|----------------------------|
| 1.9^              | (`cover_endstop`)        | **Cover endstop** input (pull-up enabled)                   |                            |

##### **Z-Probe**

| **Pin Number(s)** | **Pin Name**             | **Description**                                             | **M-code(s) and Function** |
|-------------------|--------------------------|-------------------------------------------------------------|----------------------------|
| 2.6v              | (`zprobe.probe_pin`)     | **Z-probe** input (pull-down enabled)                       |                            |
| 0.5^              | (`zprobe.calibrate_pin`) | **Z-probe calibration** pin (pull-up enabled)               |                            |

---

#### **Switches**

##### **Vacuum Control (`switch.vacuum`)**

| **Pin Number(s)** | **Pin Name**                    | **Description**                          | **M-code(s) and Function**                          |
|-------------------|---------------------------------|------------------------------------------|-----------------------------------------------------|
| 2.13              | (`switch.vacuum.output_pin`)    | Vacuum system **on/off** control         | **M801** (on), **M802** (off); Controls vacuum      |
| 2.3               | (`switch.vacuum.pwm_pin`)       | Vacuum system **PWM** power control       |                                                     |

##### **Spindle Fan Control (`switch.spindlefan`)**

| **Pin Number(s)** | **Pin Name**                      | **Description**                          | **M-code(s) and Function**                          |
|-------------------|-----------------------------------|------------------------------------------|-----------------------------------------------------|
| 2.1               | (`switch.spindlefan.output_pin`)  | Spindle fan **on/off** control           | **M811** (on), **M812** (off); Controls spindle fan |

##### **Light Control (`switch.light`)**

| **Pin Number(s)** | **Pin Name**                 | **Description**                          | **M-code(s) and Function**                          |
|-------------------|------------------------------|------------------------------------------|-----------------------------------------------------|
| 2.0               | (`switch.light.output_pin`)  | Machine light **on/off** control         | **M821** (on), **M822** (off); Controls lighting    |

##### **Tool Sensor Control (`switch.toolsensor`)**

| **Pin Number(s)** | **Pin Name**                      | **Description**                          | **M-code(s) and Function**                            |
|-------------------|-----------------------------------|------------------------------------------|-------------------------------------------------------|
| 1.22              | (`switch.toolsensor.output_pin`)  | Tool sensor **on/off** control           | **M831** (on), **M832** (off); Controls tool sensor   |

##### **Probe Charger Control (`switch.probecharger`)**

| **Pin Number(s)** | **Pin Name**                        | **Description**                            | **M-code(s) and Function**                               |
|-------------------|-------------------------------------|--------------------------------------------|----------------------------------------------------------|
| 0.23              | (`switch.probecharger.output_pin`)  | Wireless probe charger **on/off** control  | **M841** (on), **M842** (off); Controls probe charging   |

##### **Extend Function Control (`switch.extend`)**

| **Pin Number(s)** | **Pin Name**                   | **Description**                          | **M-code(s) and Function**                          |
|-------------------|--------------------------------|------------------------------------------|-----------------------------------------------------|
| 2.2               | (`switch.extend.output_pin`)   | Extend function **control**              | **M851** (extend), **M852** (retract); Controls extension mechanism |

##### **Air Control (`switch.air`)**

| **Pin Number(s)** | **Pin Name**               | **Description**                          | **M-code(s) and Function**                          |
|-------------------|----------------------------|------------------------------------------|-----------------------------------------------------|
| 0.11              | (`switch.air.output_pin`)  | Air assist **on/off** control            | **M7** (on), **M9** (off); Controls air system      |

---

#### **Spindle Control**

| **Pin Number(s)** | **Pin Name**                  | **Description**                                            | **M-code(s) and Function** |
|-------------------|-------------------------------|------------------------------------------------------------|----------------------------|
| 2.5               | (`spindle.pwm_pin`)           | Spindle **PWM** speed control                               |                            |
| 2.7               | (`spindle.feedback_pin`)      | Spindle **feedback** input (RPM monitoring)                 |                            |
| 0.19^             | (`spindle.alarm_pin`)         | Spindle **alarm** input (pull-up enabled)                   |                            |

---

#### **Temperature Control**

##### **Spindle Thermistor**

| **Pin Number(s)** | **Pin Name**                                        | **Description**                          | **M-code(s) and Function** |
|-------------------|-----------------------------------------------------|------------------------------------------|----------------------------|
| 1.31              | (`temperature_control.spindle.thermistor_pin`)      | Spindle temperature **thermistor** input |                            |

---

#### **Main Button and LEDs**

| **Pin Number(s)** | **Pin Name**                 | **Description**                          | **M-code(s) and Function** |
|-------------------|------------------------------|------------------------------------------|----------------------------|
| 1.16^             | (`main_button_pin`)          | **Main button** input (pull-up enabled)  |                            |
| 1.10              | (`main_button_LED_R_pin`)    | **Red LED** control for main button      |                            |
| 1.15              | (`main_button_LED_G_pin`)    | **Green LED** control for main button    |                            |
| 1.14              | (`main_button_LED_B_pin`)    | **Blue LED** control for main button     |                            |

---

#### **Power Management**

| **Pin Number(s)** | **Pin Name**        | **Description**                                            | **M-code(s) and Function** |
|-------------------|---------------------|------------------------------------------------------------|----------------------------|
| 0.22              | (`ps12_pin`)        | **12V power** control pin                                   |                            |
| 0.10              | (`ps24_pin`)        | **24V power** control pin                                   |                            |
| 0.26!^            | (`e_stop_pin`)      | **Emergency Stop** input (inverted, pull-up enabled)        |                            |

---

#### **Additional Sensors and Controls**

##### **Motor Alarm Pins**

| **Pin Number(s)** | **Pin Name**              | **Description**                                            | **M-code(s) and Function** |
|-------------------|---------------------------|------------------------------------------------------------|----------------------------|
| 0.0!^             | (`beta_motor_alarm_pin`)  | Beta/Y motor **alarm** input (inverted, pull-up enabled)   |                            |
| 0.1!^             | (`alpha_motor_alarm_pin`) | Alpha/X motor **alarm** input (inverted, pull-up enabled)  |                            |
| 3.25!^            | (`gamma_motor_alarm_pin`) | Gamma/Z motor **alarm** input (inverted, pull-up enabled)  |                            |

---

#### **Cover Endstop**

| **Pin Number(s)** | **Pin Name**          | **Description**                           | **M-code(s) and Function** |
|-------------------|-----------------------|-------------------------------------------|----------------------------|
| 1.9^              | (`cover_endstop`)     | **Cover endstop** input (pull-up enabled) |                            |

---

### **Notes:**

- **Pins marked with `!` are inverted.**
- **Pins marked with `^` have pull-up resistors enabled.**
- **Pins marked with `v` have pull-down resistors enabled.**
- **Pins labeled `nc` are not connected.**