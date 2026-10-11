## Need Statement

There is a need to develop a **low-cost, safe, and efficient automated fruit-cutting machine** that reduces manual effort, saves time, and ensures uniform cutting using sensors and a conveyor belt mechanism.

### 3.1 Question and answer

| Sl.No | Questions | Answer | Objective/Function/Constraint |
|---|---|---|---|
| 1 | Should the machine be automatic or manual? | The machine should perform cutting automatically after the fruit is placed. | Objective |
| 2 | Should the machine be portable or fixed? | The machine should be compact and portable. | Objective |
| 3 | What should be the maximum weight of the machine? | Less than 5 kg. | Constraint |
| 4 | What should be the approximate dimensions? | Within 45 × 30 × 40 cm. | Constraint |
| 5 | How fast should the machine cut fruits? | Target of at least 2 fruits per minute. | Constraint |
| 6 | What types of fruits should it cut? | Selected fruits such as apples and bananas. | Constraint |
| 7 | How should fruits move inside the machine? | A motor-driven conveyor belt should transport the fruits. | Function |
| 8 | How should the machine detect fruits? | A sensor should detect the fruit at the cutting position. | Function |
| 9 | How should fruits be held during cutting? | A fruit holder should prevent movement during cutting. | Function |
| 10 | How should the cutting mechanism operate? | A motor-driven blade should move downward and return after cutting. | Function |
| 11 | What should happen after cutting? | The conveyor should transfer the cut fruit into a collection container. | Function |
| 12 | What material should be used for construction? | Mainly 3D-printed parts with a suitable cutting blade. | Constraint |
| 13 | Should the cutting process be visible? | Yes, the cutting operation should be visible through a protective enclosure. | Objective |
| 14 | Should the machine be safe to operate? | Yes, it should prevent accidental contact with the blade. | Objective |
| 15 | What should be the approximate budget? | Within Rs. 5,000, subject to component selection. | Constraint |
| 16 | Should the machine be easy to operate? | Yes, it should require minimal human intervention. | Objective |
| 17 | How should the machine be controlled? | An Arduino should coordinate the motors, sensor, and cutting mechanism. | Function |
| 18 | Should the machine be easy to clean? | Yes, food-contact components should be removable and washable. | Objective |


### 3.2 Basic Survey and Requirements

**Table 2: Observations from a Literature Survey**

| Sl.No | Observation from Surveys | Requirements |
|---|---|---|
| 1 | Weight of Machine | The machine should be lightweight, compact, and portable, weighing less than 5 kg. |
| 2 | Cutting Speed & Efficiency | The machine should cut at least 2 fruits per minute with minimum delay and without jamming. |
| 3 | Cost | The machine should be developed using affordable components and 3D-printed parts to minimize manufacturing costs. |
| 4 | Safety & Enclosure | The cutting mechanism should have a transparent protective enclosure and an emergency stop system. |
| 5 | Materials to be Used | The frame should be made mainly from 3D-printed components, while the cutting blade and food-contact parts should use suitable food-safe materials. |
| 6 | Cutting Uniformity | The machine should produce neat and consistent fruit pieces without excessive crushing or damage. |
| 7 | Automation & Control | Sensors and an Arduino microcontroller should coordinate fruit detection, conveyor movement, and automatic cutting. |
| 8 | Ease of Operation & Maintenance | The machine should be user-friendly, easy to clean, and simple to maintain, with minimal manual involvement. |


### 3.3 Identifying Client's Objectives
Step 1: Prepare a list of design objectives
## 1.3 Objectives

| Sl.No | Objectives |
|------|------------|
| 01 | Machine should be semi-automatic. |
| 02 | Machine should be compact and portable. |
| 03 | Machine should maintain hygiene during fruit cutting. |
| 04 | Machine should be safe and user-friendly. |

## Problem definition version 1.1 :-
The problem is to design an automatic fruit and vegetable cutting machine that reduces the time and effort needed for food preparation. It should handle different types of fruits and vegetables and produce uniform cuts.

### 3.4 Identify constraints
Step 1: Prepare a list of design constraints

| Sl.No | Constraints |
|------|-------------|
| 01 | Machine should be light weighted and portable. |
| 02 | Machine should be compact in size. |
| 03 | Machine should cut one fruit at a time. |
| 04 | Machine should handle the selected types and sizes of fruits and vegetables. |
| 05 | Machine should produce uniform and consistent cuts. |
| 06 | Machine should work continuously for the required operating period. |
| 07 | Machine should be stable and durable during operation. |
| 08 | Food-contact parts should be made of non-toxic and food-safe materials. |
| 09 | Cost of the machine should be within the specified budget. |
| 10 | Blade and moving parts should be designed for safe operation. |

## Problem definition version 1.2 :-
The problem is to design an automatic fruit and vegetable cutting machine that reduces the time and effort needed for food preparation. It should handle different types of fruits and vegetables and produce uniform cuts.To design and develop a compact, portable, and budget-friendly fruit and vegetable cutting machine that safely cuts one unit at a time with uniform consistency. The system must ensure continuous and stable operation across selected fruit types while utilizing food-safe, non-toxic materials and enclosed moving parts to guarantee operator safety.

### 3.5 Establish Functions
Step 1: Prepare a list of design functions

| Sl.No | Functions |
|------|-----------|
| 01 | Receive fruits and vegetables for cutting. |
| 02 | Hold the fruit or vegetable securely during operation. |
| 03 | Prevent the machine from slipping during operation. |
| 04 | Guide the fruit or vegetable towards the cutting mechanism. |
| 05 | Cut different selected types and sizes of fruits and vegetables. |
| 06 | Produce uniform pieces of consistent size and shape. |
| 07 | Collect the cut pieces after cutting. |
| 08 | Minimize food wastage during the cutting process. |
| 09 | Allow the user to start and stop the machine easily. |
| 10 | Protect the user from contact with the cutting mechanism. |

### Problem definition :-
The problem is to design an automatic fruit and vegetable cutting machine that reduces the time and effort needed for food preparation. It should handle different types of fruits and vegetables and produce uniform cuts.To design and develop a compact, portable, and budget-friendly fruit and vegetable cutting machine that safely cuts one unit at a time with uniform consistency. The system must ensure continuous and stable operation across selected fruit types while utilizing food-safe, non-toxic materials and enclosed moving parts to guarantee operator safety.
To design a device that receives, holds, cuts, and collects fruits and vegetables into uniform pieces with minimal waste, while ensuring safe and simple start-stop operation.