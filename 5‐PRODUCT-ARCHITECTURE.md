1 hopper : used to collect inputs
2 color sensor:to sense the colored object
3 bin: to collect outputs
4 conveyor belt: this belt moves materials
5  servo motor:for linkage mechanism
6 Ardiono UNO :to send the message to servo motor
7 dc motor: used for all operators
 
  

## PUGH CHART
|design objective|weight|design1|design2|design3|design4|
|----------------|------|-------|-------|-------|-------|
|safety|9|+|+|+|+|
|Ease of use|7|0|-|-|0|
|portability|5|++|-|+|--|
|Use of standard|6|+|+|+|+|
|Cost|6|+|--|+|+|
|score(+)|  |31|15|26|21|
|score(-)|  |0|19|7|10|
|total|   |31|-4|19|11|
## 5.2selected design:design1
<img width="1600" height="865" alt="WhatsApp Image 2026-11-12 at 10 57 36 AM" src="https://github.com/user-attachments/assets/010dc148-edb5-4950-8664-f18d0ff2cca1" />



## 5.3 product architecture
Base: conveyor belt
Frame: feeder which is held by the supporter
Sensing Unit: TCS3200 colour sensor detects the colour of objects.
Control Unit: ESP32 processes the colour sensor signals.
Sorting Mechanism: SG90 servo motors operate the servo controller arms to direct objects.
Feeding Unit: Acrylic tube and holder guide objects towards the sensing area.
Display Unit: 20×4 I2C LCD displays the detected colour and sorting information.
Collection Unit: Three sorting bins collect objects according to their respective colours.
Circuit Unit: Breadboard and connecting wires provide electrical connections between components.

## 5.4function clustering
<img width="1536" height="1024" alt="WhatsApp Image 2026-11-12 at 10 50 52 AM" src="https://github.com/user-attachments/assets/31b7f8cf-1f2a-44f7-8ccf-2bcb65cfb2fc" />



## 5.5interaction between subsystems
<img width="1677" height="592" alt="image" src="https://github.com/user-attachments/assets/be8103bd-a847-44eb-8bc3-b6656ccdfce0" />





