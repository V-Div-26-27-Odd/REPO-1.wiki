 Color SORTING MACHINE :

An automatic color sorting machine built with an Arduino Uno, a TCS3200 / TCS230 color sensor, and servo motors uses optical light-to-frequency conversion and mechanical actuation to categorize small objects (such as candies, beads, or plastic tokens) into designated collection bins.

Core System Components

• Arduino Uno: The central processing unit (CPU) that executes embedded logic, polls the sensor, evaluates color thresholds, and commands the servo motors.
• TCS3[2] Color Sensor: A light-to-frequency converter featuring an 8x8 array of photodiodes with red, green, blue (RGB), and clear filters. It measures reflected light intensity and outputs a square wave whose frequency corresponds to the light level.
• Top Servo Motor (Feed/Positioning): Moves the object from the loading platform or chute into the scanning position directly beneath the color sensor.
• Bottom Servo Motor (Guide/Collection): Rotates a guide rail, funnel, or ramp to a specific angular position corresponding to the detected color category, dropping the object into its matching bin.

NEED STATEMENT
## 3.1 : QUESTION AND ANSWERS 

 |QUESTIONS    | ANSWERS  |
 |-------------|----------|
 | which type of sorting machine?| color sorting machine|
|how it gets sorted ?|using colour sensor|
|where are the sorted parts collected?|the parts are collected in the collection bin|
|what controls the system?|aurdino|
|how are the objects transported?|through a tube|
|what is the power source|dc power supply|
|what is the input device|ir sensors|
|what is the output device?|servo motors and colour sensors|
|what is the sorting principle?|refelctivity of objects|
|why is a servo motor selected?|precise angular control|
|what safety feature is required?|insulated wiring|
|what material is used for machine frames?|acrylic or wood|
|Is the machine portable?|yes|
|what makes machine portable?|compact frame and lightweight materials|
|how are components connected?|jumper wires and connectors|
|can the machine operate continuosly?|yes, with stable power supply and power maintainance|
|how is sorting mechanism protected?|protective casing|
|how is machine tested?|by passing different colour objects through tube|
|how is noice reduced?|proper motor mounting|



## 3.2 basic survey and requirements

1. Basic Preliminary Survey

Before selecting parts or writing code, evaluate the following operational parameters to ensure reliable sorting:
• Object Characteristics: Measure the size, weight, surface texture, and reflectivity of the items. Glossy or translucent objects reflect light differently than matte items and require tighter sensor calibration.
• Color Distinctiveness: Check the contrast between target colors. Separating primary colors (red, green, blue) is straightforward, whereas distinguishing subtle shades (like yellow vs. orange) requires controlled lighting and precise RGB thresholds.
• Ambient Lighting Conditions: Survey the operating environment for stray light. External sunlight or flickering room lights can distort sensor readings, meaning the scanning chamber must be enclosed.
• Throughput and Speed: Estimate how many items need to be sorted per minute. High-speed sorting requires fast servo response times and smooth gravity-fed chutes without jamming.
• Budget and Scale: Define whether the system is a low-cost educational prototype (using an Arduino Uno and hobby servos) or a continuous-duty commercial unit.

2. Core System Requirements


Hardware & Electronic Requirements

• Microcontroller: An Arduino Uno (or compatible board) to process sensor signals and generate PWM control signals for the motors.
• Color Sensor: A TCS3200 / TCS230 programmable color light-to-frequency converter equipped with built-in white LEDs to illuminate the target object evenly.
• Actuators: Two micro servo motors (such as SG90 or MG90S). One servo controls the feeding mechanism, and the second rotates the sorting chute.
• Power Supply: A stable 5V DC power source (at least 1A to 2A) to prevent voltage drops when both servos move simultaneously.
• Wiring & Prototyping: Jumper wires, a breadboard or custom PCB, and a status indicator (like an LCD display or LEDs) if real-time feedback is needed.

Mechanical & Structural Requirements

• Feeding Hopper & Chute: An angled funnel or tube that aligns objects into a single-file line so they enter the scanning zone one at a time.
• Darkened Scanning Chamber: An opaque enclosure around the TCS3200 sensor that blocks external light and holds the object at a fixed distance (typically 1 cm to 2 cm) from the lens.
• Diverter Ramp & Collection Bins: A rotating guide arm attached to the bottom servo that directs sorted items into separate containers.
• Frame Material: Lightweight, rigid materials such as 3D-printed PLA, laser-cut acrylic, or sturdy foam board.

Software & Calibration Requirements

• Arduino IDE & Libraries: The Arduino development environment with the standard Servo.h library installed.
• Calibration Routine: A test sketch to record baseline Red, Green, and Blue pulse-width values for each target color under final operating lighting.
• Threshold Logic: Conditional statements (if-else or switch-case) in the main loop to map measured RGB ranges to specific servo angles.

## 3.3 identifying clients objectives

Key Clients and Target Industries

• Food and Agriculture Processors: Grain mills, coffee roasters, nut packers, and produce facilities use optical sorters to remove discolored, unripe, or defective crops.
• Recycling and Waste Management Plants: Material recovery facilities (MRFs) rely on color sorting to separate mixed plastics (such as PET bottles and HDPE flakes) by resin color to increase resale value.
• Pharmaceutical and Nutraceutical Companies: Drug manufacturers use high-speed color detection to verify pill coatings and separate mixed or defective tablets and capsules.
• Manufacturing and Packaging Lines: Factories producing hardware, toys, or electronics components deploy sorters for quality control and automated packaging of color-coded parts.
• Educational and Research Institutions: Engineering students, robotics clubs, and STEM educators build small-scale Arduino-based models to teach automation, sensor calibration, and mechatronics.

Common Objects Sorted by Scale


1. Industrial & Commercial Scale Objects

• Agricultural Commodities: Rice grains, coffee beans, pulses, lentils, peanuts, almonds, berries, and diced vegetables.
• Recyclable Materials: Shredded plastic flakes, glass cullet, bottle caps, and crushed metal scraps.
• Industrial Goods: Pharmaceutical capsules, tablets, ceramic tiles, colored glass beads, and small injection-molded fasteners.

2. DIY / Prototype Scale Objects (Arduino & Servo Projects)

• Confectionery: Skittles, M&M's, Jelly Beans, and colored gumballs.
• Hobby & Craft Items: Wooden beads, plastic tokens, buttons, marbles, and small LEGO bricks.
• Educational Props: Colored wooden blocks, foam balls, and painted paper discs.

## 3.4 identify constraints
Size constraint: The machine must have a compact structure that fits within the designated prototype dimensions.
Budget constraint: Components and materials must be affordable and easily available.
Colour detection: The sensor must reliably distinguish between black and white coins.
Sorting accuracy: Coins must be directed into their respective collection sections with minimum errors.
Conveyor speed: The belt speed must allow sufficient time for accurate colour detection and sorting.
Coin alignment: The feeder must ensure coins enter the conveyor belt in a controlled manner.

## 3.5 establish functions
Feed coins: Release coins onto the conveyor belt in a controlled manner.
Transport coins: Move coins from the feeding section to the detection section.
Detect colour: Identify whether the coin is black or white using a colour sensor.
Process signal: Send the detected colour information to the controller.
Control sorting mechanism: Activate the sorting mechanism according to the detected colour.
Separate coins: Direct black and white coins into their respective paths.
Collect coins: Store the sorted coins in separate collection compartments.

