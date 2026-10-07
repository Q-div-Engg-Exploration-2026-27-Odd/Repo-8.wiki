Project: Automatic Fruit Cutting Machine
Problem:
Manual fruit cutting takes time, requires continuous human effort, and may result in uneven cutting.
Objective:
To design a simple fruit-cutting machine that can cut fruits with less human effort using a crank mechanism and sensors.

## 2.1. Main Working
Fruit is placed into the hopper,
The fruit moves through the feeding path,
A sensor detects the fruit,
A motor drives the crank mechanism,
The crank converts rotary motion into reciprocating motion,
The reciprocating blade moves up and down to cut the fruit,
Cut pieces fall into the collection container,
A sensor can monitor the container level and stop the system when it becomes full.

## 2.2. Main Subsystems
Fruit feeding subsystem – guides the fruit into the cutting area,
Fruit detection subsystem – detects the presence of fruit,
Cutting subsystem – blade performs the cutting,
Crank mechanism subsystem – converts rotary motion to reciprocating motion,
Drive subsystem – motor provides rotary motion,
Collection subsystem – collects the cut pieces,
Container-level monitoring subsystem – detects when the container is full,
Control subsystem – Arduino/ESP32 controls the sensors and motor.
### 2.3. Important Components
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

## 2.4. Key Mechanism
Motor → Crank → Connecting rod → Blade
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/PRATHI~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/PRATHI~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


CUNFAN CF-702 Smart Vegetable Cutter – Operational Functions and   Process Flow |   |  
-- | -- | --
Step No. | Function | Process Description | Stage Type | Column1 | Column2
1 | Feeding | Fruit/vegetable is placed into   the machine | Operational Flow |  
2 | Conveying | Conveyor   moves the material toward the cutter | Operational Flow |  
3 | Detection | Sensors monitor the operation | Operational Flow |  
4 | Cutting | Cutting   mechanism cuts the material | Operational Flow |  
5 | Collection | Cut pieces are collected at the   output | Operational Flow |  
— | Safety Control | Sensors help stop the machine when required | System Monitoring /   Protection



</body>

</html>

