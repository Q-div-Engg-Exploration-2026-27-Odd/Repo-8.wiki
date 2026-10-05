### Gathering Pertinent Information

🍎 Project: Automatic Fruit Cutting Machine
Problem:
Manual fruit cutting takes time, requires continuous human effort, and may result in uneven cutting.
Objective:
To design a simple fruit-cutting machine that can cut fruits with less human effort using a crank mechanism and sensors.

⚙️ Main Working
Fruit is placed into the hopper,
The fruit moves through the feeding path,
A sensor detects the fruit,
A motor drives the crank mechanism,
The crank converts rotary motion into reciprocating motion,
The reciprocating blade moves up and down to cut the fruit,
Cut pieces fall into the collection container,
A sensor can monitor the container level and stop the system when it becomes full.

🔩 Main Subsystems
Fruit feeding subsystem – guides the fruit into the cutting area,
Fruit detection subsystem – detects the presence of fruit,
Cutting subsystem – blade performs the cutting,
Crank mechanism subsystem – converts rotary motion to reciprocating motion,
Drive subsystem – motor provides rotary motion,
Collection subsystem – collects the cut pieces,
Container-level monitoring subsystem – detects when the container is full,
Control subsystem – Arduino/ESP32 controls the sensors and motor.

🔧 Important Components
Component,
Function,
Motor,
Provides rotary motion,
Crank mechanism,
Converts rotary motion to reciprocating motion,
Blade,
Cuts the fruit,
Arduino/ESP32,
Controls the system,
Photoelectric/IR sensor,
Detects fruit,
Ultrasonic/capacitive sensor,
Detects container level,
Motor driver,
Controls motor power,
Hopper,
Holds and guides fruit,
Container,
Collects cut pieces.

⭐ Key Mechanism
Motor → Crank → Connecting rod → Blade
