### 4.1.Establishing functions


Establishing Function of the Automated Fruit-Cutting Machine
Main Function: To automatically cut fruits into pieces using a conveyor belt, a fruit-detection sensor, and an automated cutting mechanism with minimal manual effort.
Establishing Function in Box Format
ESTABLISHING FUNCTION
Automated Fruit-Cutting Machine
Automatically transport, detect, position, cut, and collect fruits with minimal human intervention.

Functional Inputs and Outputs
INPUTS
Whole fruits • Electrical energy • Human command

MAIN FUNCTION
Transport and automatically cut fruits using a sensor-controlled conveyor and cutting mechanism.

OUTPUTS
Cut fruit pieces • Fruit waste or juice, if produced


Sub-functions
1. Feed: Accept whole fruits at the input.
2. Transport: Move fruits using the conveyor belt.
3. Detect: Sense the presence of a fruit at the cutting position.
4. Position: Stop and hold the fruit in the cutting zone.
5. Cut: Move the blade downward to cut the fruit.
6. Reset: Return the blade to its initial position.
7. Discharge: Restart the conveyor and transfer cut pieces to the collection container.
8. Control: Coordinate the sensor, conveyor motor, and cutting mechanism.
Expected outcome: A compact, low-cost prototype that reduces manual effort, improves cutting consistency, and demonstrates basic automation in fruit processing.
Phase 2: Functional Decomposition
Break down the fruit cutting machine into its core functional sub-systems.
 This allows engineering teams to brainstorm isolated mechanisms for each task:
[Fruit Input / Hopper] ➔ [Positioning / Feeding] ➔ [Cutting Mechanism] ➔ [Discharge / Collection]


Phase 3: Concept Generation (Morphological Matrix)
By combining different mechanical answers for each sub-system, engineers can map out several distinct machine concepts:
Sub-System	Option A (Mechanical Rotary)	Option B (Linear/Reciprocating)	Option C (Centrifugal / Pneumatic)
1. Feeding Unit	Gravity-fed Hopper	Manual Pusher / Ram	Automated Conveyor Belt
2. Fruit Orientation	V-shaped Guide Troughs	Rotating Centralizing Slit Plate	Centrifugal Drum Roller
3. Actuation Power	Electric AC Motor + Pulleys	Pneumatic Cylinder Actuator	High-torque DC Servo Motors
4. Cutting Profile	Rotating Interchangeable Discs	Interlocking Grid Blade Net	3D Crosscut Blade Assembly
Phase




Level 1: Sub-Functions
1. Material Feeding & Handling
• Receive Raw Material: Accept bulk fruit via a hopper, conveyor belt, or manual chute.
• Transport/Feed Fruit: Guide or push fruit continuously toward the cutting chamber using gravity, augers, or feed rollers.
• Align/Orient (Optional): Position asymmetric fruits uniformly for specialized cuts.

2. Cutting & Processing
• Slicing: Turn rotating or reciprocating blades to cut whole fruit into flat sections.
• Dicing/Cubes (3D Cutting): Combine slicing knives, circular slitters (round knife sets), and crosscut knife assemblies to form cubic pieces.
• Shredding/Julienne: Pass fruit through fine grid or comb-like blade arrays to create strips.

3. Power & Drive Transmission
• Generate Power: Convert electrical energy into mechanical rotation via an AC/DC motor (e.g., 1 HP or higher).
• Transfer Motion: Transmit torque and adjust rotational speeds using gears, belts, pulleys, or direct drives.

4. Discharge & Collection
• Eject Cut Pieces: Force processed fruit out of the cutting chamber via centrifugal force or gravity drop.
• Collect Output: Guide cut portions into external containers, bins, or downstream conveyor lines.

5. Control & Safety Operations
• Regulate Operation: Manage power state, cycle speed, and emergency stops via an operator control panel or PLC.
• Ensure Safety: Implement mechanical guards, interlock switches on hoppers/doors, and overload circuit protection.




### 4.2. Function tree
<img width="1312" height="1199" alt="image" src="https://github.com/user-attachments/assets/65723bfc-4197-4fc3-842e-291b026ba50a" />




### 4.3. Morphological chart

<img width="996" height="427" alt="image" src="https://github.com/user-attachments/assets/82d97131-9d42-43c6-855b-1cdc668a64bb" />


### 4.4 Generated Concepts 

### Design 1: 
<img width="1136" height="1598" alt="WhatsApp Image 2026-10-07 at 9 00 04 AM (1)" src="https://github.com/user-attachments/assets/1551319a-d685-4f1d-8a84-17743eb24503" />



### Design 2:
<img width="1600" height="1232" alt="WhatsApp Image 2026-10-07 at 9 00 04 AM" src="https://github.com/user-attachments/assets/b8c4d8c2-55bb-49a5-a802-237d36543ef8" />



### Design 3:
<img width="1342" height="1598" alt="WhatsApp Image 2026-10-07 at 9 00 05 AM" src="https://github.com/user-attachments/assets/6dde7855-d4d3-4324-8067-c874219df67a" />



### Design 4:
<img width="958" height="1280" alt="WhatsApp Image 2026-10-06 at 11 07 40 PM" src="https://github.com/user-attachments/assets/4a044eff-7989-4db9-ac3c-8aedc3442944" />


 

 
 
 
 
 
 
 








