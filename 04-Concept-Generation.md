### 4.1.Establishing functions


Phase 1: Establish Product Design Specifications (PDS)
Before generating concepts, core constraints must be clearly defined:

• Food Safety Standards: All contacting components must use food-grade Stainless Steel (SS304 or SS316). The assembly must feature a split, detachable design for easy washing to avoid microbial contamination.

• Input Diversity: The machine must accommodate varying fruit properties (e.g., soft fibers in mangoes, hard cores in apples, and slippery surfaces in citrus).

• Output Capabilities: Capabilities should target uniform slicing, dicing, or cubing (such as standard 10mm or 15mm cubes) with minimal juice loss.

• Target Capacity: Small-to-mid scale automation typically targets 50 to 100g/h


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




### 4.3. Function clustering 
<img width="637" height="427" alt="image" src="https://github.com/user-attachments/assets/b59c2be1-2554-4b9e-a883-f0c50daec518" />






### 4.4. Sub-Systems functions
 
1.Main Sub-Functions

2.Feed the fruit

3.Position and orient the fruit

4.Hold the fruit securely

5.Apply cutting force

6.Slice / dice / segment the fruit

7.Transmit power to the cutting mechanism

8.Control cutting speed

9.Collect the cut pieces

10.Separate peel, seeds, or waste

11.Ensure operator safety

12.Prevent fruit damage and jamming

13.Allow easy cleaning and maintenance






### 4.5.Morphological chart 
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
 
--
Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4
1 | Microcontrollers | aurdino nano | respberry pi | aurdino uno | ESP32
2 | Position fruit | Gravity feed chute | Rotating platform | Conveyor | Adjustable guide
3 | Cut fruit | Circular blade | Guillotine blade | Rotary cutter | Reciprocating blade
4 | Detect fruit | IR sensor | Ultrasonic sensor | Proximity sensor | Photoelectric sensor
5 | Power the cutter | DC gear motor | Johnson motor | Stepper motor | Servo motor
6 | Collect the cut pieces | Collection container | Tray | Basket | Removable box
7 | Control cutting operation | Push button | slide button | rotary encoder | regulator switch

<!--EndFragment-->
</body>
</html>



### 4.4 Generated Concepts 

Design 1: 

 
 
 
 
 
 
 
 






