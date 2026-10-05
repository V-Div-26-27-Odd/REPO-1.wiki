SORTING MACHINE :

Grains such as rice, wheat, pulses, and other food grains often contain unwanted contaminants such as stones, dust, glass particles, metal pieces, husk, and other foreign materials due to harvesting, transportation, storage, and handling. Manual cleaning and sorting of grains is time-consuming, labour-intensive, and may not provide consistent or reliable separation of all contaminants.

Therefore, there is a need to design and develop a grain sorting machine that can efficiently identify and separate different types of unwanted materials from grains while minimizing grain loss. The proposed system should use suitable mechanical and sensing mechanisms to detect and separate contaminants such as stones, dust, glass particles, and metals from the grain flow.

The machine should be simple, compact, economical, easy to operate and maintain, while providing effective separation and maintaining the quality of the cleaned grains. The system should also ensure safe operation, continuous or controlled grain flow, and minimum damage to the grains during the sorting process.

NEED STATEMENT 👍 
3.1 : QUESTION AND ANSWERS 
 |QUESTIONS    | ANSWERS  |
 |-------------|----------|
 | which type of sorting machine?| grain sorting machine|
 |how to accept the grains ?| through funnel|
|how do the grains move|through conveyor belt|
|how do we separate small particles|through mesh or sieving|
|how do we separate stones|using vibrator|
|how do we separate glass?|optical detection|
|how do we separate metals?|using a magnet|
|how do we separate dust particles|using a blower|
|does the machine needs a person to operate it continuously?|no, the operator mainly needs load the machine|
|how will the mchine know when a grain or the contaminant is passing?|an IR/proxymity sensor can detect the objects|
|what is controlling the entire system?|ESP32 microcontroller|
|where the grains are getting collected ?|in a collection bin|
|where the contaminants are being collected?|in the disposal bin|
|how will the components get power?|through DC power supply|
|whether it is compatable or no?|yes it is easy to carry|
|how many grams can it sustain at a time|500g|
|how long will it take to complete the process?|5 mins|
|how is it better than manual sorting|it will save time and manual efforts|
|how to sort the big particles from grains?|we can keep angle acceptor|
|how to sort the different coloured or different sized grains?|we can use colour/size detector

3.2 basic survey and requirements
Basic Survey of Grain Sorting Systems
* Market Need: Essential for modern agribusiness to eliminate foreign bodies, discolored kernels, and damaged crops to meet strict food safety and export standards.
* Core Technologies:
	• Optical Color Sorters: Uses high-resolution CMOS/CCD cameras and AI algorithms to detect surface defects and color variations.
	• Gravity/Weight Sorters: Utilizes density separation and air flow to isolate lighter impurities or hollow grains.
	• Mechanical/Sieve Sorters: Relies on physical vibration and perforated screens for dimensional sizing and grading.
Technical and Operational Requirements
* Sorting Accuracy: High-speed real-time detection yielding over 95% impurity removal efficiency per pass.
* Throughput Capacity: Scalable processing speeds ranging from small farm-scale units (hundreds of kg/hour) to industrial processing plants (several tons/hour).
* Ejection Mechanism: Rapid pneumatic ejectors (compressed air nozzles) that precisely blast away defective grains without disrupting the main flow.
* User Interface: Programmable logic controllers (PLCs) or digital signal processors (DSPs) allowing operators to adjust sensitivity, color parameters, and grain profiles.
* Durability and Maintenance: Dust-resistant enclosures, easy-to-clean feeding chutes, and low-maintenance pneumatic and optical components.
3.3 identifying clients objectives
Quality & Market Premium Objectives
​Defect Elimination: Removing discolored grains, chalky kernels, diseased seeds, mold, and damage caused by insects or weathering.
​Foreign Material Removal: Extracting non-grain debris such as stones, glass, metal fragments, mud balls, plastic, or weed seeds.
​Grade Standardization: Sorting output into precise purity levels (e.g., Export Grade vs. Standard Grade) to command premium market prices.
​Uniform Aesthetics: Ensuring visual uniformity in size, shape, and color to meet buyer expectations.
​2. Economic & Yield Optimization
​Maximized Good Grain Yield: Precision ejectors minimize the accidental rejection of good grains along with defects (lowering the reject-to-good ratio).
​Labor Reduction: Automating high-volume manual sorting to significantly cut labor costs and human error.
​By-Product Valorization: Sorting rejected grains into secondary streams suitable for animal feed or industrial processing rather than discarding them as waste.
​3. Food Safety & Regulatory Compliance
​Contaminant & Toxin Control: Eliminating grains affected by mycotoxins (such as aflatoxins or ergot) that cannot be detected by standard mechanical sieves.
​Traceability & Certification: Meeting international export standards, food safety regulations (HACCP, FDA), and customer audit requirements.
3.4 identify constraints-PROBLEM DEFINITION VERSION 1.1
Based on the spreadsheet, the design and operational constraints (marked in the rightmost column) are:
* System Controller: The entire system must be controlled using an ESP32 microcontroller.
* Power Source: Components must be powered through a DC power supply.
* Portability: The machine must be compact and easy to carry.
* Capacity Limit: The system can only sustain a maximum load of 500g at a time.
* Processing Time: The entire sorting process must be completed within 5 minutes.
3.5 establish functions-PROBLEM DEFINITION VERSION 1.2
* Grain Intake & Movement: Accepts grains via a tunnel and transports them through the machine using a conveyor belt.
* Mechanical Separation:
	• Filters out small particles using mesh or sieving.
	• Removes stones using a vibrating mechanism.
	• Clears out light dust particles using a blower.
* Automated Monitoring: Uses an IR/proximity sensor to detect when grains or contaminants pass through the sorting section.
* Low-Intervention Operation: Functions autonomously once an operator initially loads the machine.
* Advanced Sorting Mechanisms:
	• Isolates large particles into a specific bin using an angled acceptor.
	• Differentiates between various grain sizes and shades using a color and size detector.
* Operational Efficiency: Optimizes the workflow to save time and reduce manual effort compared to traditional manual sorting. 



