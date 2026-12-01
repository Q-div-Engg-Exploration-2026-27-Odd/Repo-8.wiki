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

## 1.3 Objectives

| Sl.No | Objectives |
|---|---|
| 01 | Machine should be automatic with minimal human involvement. |
| 02 | Machine should be compact, lightweight, and portable. |
| 03 | Machine should maintain hygiene and provide uniform fruit cutting. |
| 04 | Machine should be safe, user-friendly, and easy to operate. |


## Problem definition version 1.1 :-
Preparing fruits and vegetables for cooking and consumption involves several manual activities, particularly cutting them into smaller pieces. This process requires considerable time, physical effort and repeated handling of sharp cutting tools. When a large quantity of fruits and vegetables needs to be prepared, manual cutting becomes tiring and reduces the overall efficiency of food preparation. It can also lead to unevenly sized pieces, operator fatigue and accidental hand injuries.

Another major difficulty in manual cutting is maintaining consistency in the size and shape of the cut pieces. Different fruits and vegetables have different shapes, sizes and levels of firmness, making the cutting process more challenging. Performing the same operation repeatedly can also become inconvenient and time-consuming for the operator.

The main challenge is to reduce dependence on manual cutting methods and make the process easier, faster and safer. There is a need for a suitable machine that can handle fruits and vegetables, position them properly for cutting, perform the cutting operation with minimum human effort and collect the cut pieces in an organized manner.

The initial design concept is to develop an automatic fruit and vegetable cutting machine that simplifies the cutting process, reduces repetitive manual work and improves overall cutting efficiency. The machine is intended to provide a convenient solution for small-scale food preparation environments while reducing operator involvement and making the process more reliable.



### 3.4 Identify constraints

| Sl.No | Constraints |
|---|---|
| 01 | The total weight of the machine should not exceed 5 kg. |
| 02 | The dimensions of the machine should be approximately 45 cm × 30 cm × 40 cm. |
| 03 | The machine should be capable of cutting at least 2 fruits per minute. |
| 04 | The prototype should be designed to cut selected fruits such as apples and bananas. |
| 05 | The machine should be manufactured mainly using 3D-printed components and affordable materials. |
| 06 | The cutting mechanism must be enclosed with a protective cover to prevent accidental contact with the blade. |
| 07 | The machine should operate using a low-voltage power supply suitable for the motors and electronic components. |
| 08 | Food-contact components must be made from suitable food-safe materials and should be easy to clean. |


## Problem definition version 1.2 :-
The existing manual fruit-cutting process has several limitations in terms of speed, cutting consistency and human effort. Cutting fruits individually requires considerable time, especially when preparing large quantities. Maintaining uniform cutting sizes through manual methods is difficult, and repeated handling of sharp knives increases the possibility of accidental injuries. These challenges reduce overall efficiency and make the cutting process tiring for the operator.

To overcome these limitations, an automatic fruit-cutting system is required that can transport fruits to a specific cutting position, hold them securely and perform the cutting operation in a controlled manner with minimum human intervention. The system should also ensure smooth movement of fruits and convenient collection of the cut pieces.

The proposed machine should be capable of handling selected fruits such as apples and bananas while achieving a target cutting capacity of at least 2 fruits per minute. It should provide consistent cutting performance and operate reliably during repeated cutting operations.

The machine should incorporate suitable safety arrangements to protect the operator from the cutting blade. It should also be easy to operate, clean and maintain, while ensuring proper handling of fruits throughout the cutting process.

The main challenge is to develop a simple, reliable and economical automatic fruit-cutting machine that reduces manual effort, saves preparation time, improves cutting consistency and is suitable for small-scale food preparation applications.

### 3.5 Establish Functions

| Sl.No | Functions |
|---|---|
| 01 | Transport fruits from the input section to the cutting area using a conveyor belt. |
| 02 | Detect the presence and position of fruits using an IR sensor. |
| 03 | Automatically stop the conveyor belt when the fruit reaches the cutting position. |
| 04 | Hold the fruit securely in position to prevent movement during cutting. |
| 05 | Activate the motor-driven cutting mechanism to cut the fruit into pieces. |
| 06 | Retract the cutting blade to its original position after completing the cutting operation. |
| 07 | Restart the conveyor belt and transfer the cut fruit pieces into a collection container. |
| 08 | Coordinate the sensors, conveyor motor, and cutting mechanism using an Arduino microcontroller for repeated automatic operation. |


### Problem definition :-

Cutting fruits and vegetables is an important part of daily food preparation, but performing this task manually requires considerable time, physical effort and continuous human attention. Traditional cutting methods often result in uneven cutting sizes, operator fatigue, reduced productivity and possible injuries due to the repeated handling of sharp knives. These problems become more challenging when a large quantity of fruits and vegetables needs to be prepared within a limited time. Therefore, there is a need for an automatic cutting machine that can simplify the process, reduce manual work and provide consistent cutting results.

The main aim of this project is to design and develop an Automatic Fruit and Vegetable Cutter Machine using mechanical and electronic components. The proposed machine uses an ESP32 microcontroller as the main control unit to coordinate the overall operation. An IR sensor is used to detect the presence of fruits and send signals to the controller. A motor-driven conveyor belt is provided to transport the fruits towards the cutting area. When the fruit reaches the required position, the conveyor stops and a fruit-holding mechanism keeps it stable during the cutting operation. A motor-operated cutting blade performs the cutting process, while a collection tray receives the cut pieces after cutting.

The integration of these components is intended to reduce the need for continuous manual handling and make the cutting process more systematic and efficient. The ESP32 controls the sequence of operations based on the signals received from the IR sensor, helping coordinate fruit movement and the cutting mechanism. The conveyor system, holding arrangement and cutting mechanism work together to carry out the operation with minimum human intervention.

Another important consideration in this project is to make the machine easy to operate, safe to use, convenient to clean and suitable for handling selected fruits and vegetables. Proper attention must be given to the stability of the machine, protection around the cutting blade and hygienic handling of food materials. Overall, this project aims to develop a practical and economical automatic cutting machine that reduces preparation time, minimizes physical effort, improves cutting consistency and demonstrates the application of mechanical systems, electronics and automation in everyday food preparation.
