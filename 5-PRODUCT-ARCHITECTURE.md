1 hopper : used to collect inputs
2 color sensor:to sense the colored object
3 bin: to collect outputs
4 conveyor belt: this belt moves materials
5  servo motor:for linkage mechanism
6 Ardiono UNO :to send the message to servo motor
7 dc motor: used for all operators
 
  

PUGH CHART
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
5.2selected design:design1
<img width="1600" height="1187" alt="WhatsApp Image 2026-11-12 at 9 04 43 AM" src="https://github.com/user-attachments/assets/2fedabe0-56e0-416b-8bc6-11ceed19e6ce" />


5.3 product architecture
Base: conveyor belt
Frame: feeder which is held by the supporter
Sensing Unit: TCS3200 colour sensor detects the colour of objects.
Control Unit: Arduino Uno processes the colour sensor signals.
Sorting Mechanism: SG90 servo motors operate the servo controller arms to direct objects.
Feeding Unit: Acrylic tube and holder guide objects towards the sensing area.
Display Unit: 20×4 I2C LCD displays the detected colour and sorting information.
Collection Unit: Three sorting bins collect objects according to their respective colours.
Circuit Unit: Breadboard and connecting wires provide electrical connections between components.

5.4 function clustering
<img width="1264" height="843" alt="WhatsApp Image 2026-11-12 at 9 13 32 AM" src="https://github.com/user-attachments/assets/5a1abee2-bc57-457c-826d-1e820ff350cd" />

interaction between subsystems
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3a938c63-0815-4993-9a41-ccff052e1f9a" />



