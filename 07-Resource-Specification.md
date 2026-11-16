##  7.1 Project and over-view
The Automated Box-Style Fruit Cutting Machine is a compact, enclosed electromechanical system designed to slice and dice fruits with high speed, precision, and hygiene. Engineered inside a protective stainless-steel and acrylic box frame, the system automates the entire preparation process—from feeding and optical detection to clamping, cutting, and clean discharge.


## 7.2 Components used 
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/b5841f71-c458-4d99-b676-a1be6e24a39b" />


## 7.3 Load and Torque calculations 

1. Conveyor Belt Torque (2 Fruits)

• Given: mf = 0.40kg,mb=0.30kg,mu=0.3,r=0.025m,g=9.81m/s^2,FoS = 1.5


• Total Mass(M): 0.40 + 0.30 = 0.70 kg


• Normal Force(N): 0.70 * 9.81 = 6.87


• Frictional Force: 0.3 * 6087 = 2.06N 


• Roller Torque: 2.06 * 0.025 = 0.052N.m 


• Design Torque: 0.052 * 1.5 = 0.078N.m(0.80 kg.cm) 



2. Cutting Actuator Torque (1 Fruit per Cut)

• Given: F_cut = 60N ,Wc=5N, p=0.008m, n=0.40, FoS=1.5


• Total Load F(total): 60 + 5 = 65N


• Cutting Torque (Tcut): 65*0.008/2*3.14*0.04 =0.207N.m  

• Design Torque: 0.207 * 1.50 = 0.31 N.m(3.16 kg.cm)




## 7.4 Motor Selection 
4.1 Conveyor Drive Motor 
• Selected Motor: 12V DC Geared Motor (60 RPM)


• Rated Torque:2.0 to 3.0kg .cm 


• Key Specs: 12V DC,0.5to 1.0A load current, metal gearbox


• Reason for Selection: Delivers steady, low-speed, high-torque rotation to move fruits smoothly without slipping or rolling off the belt.


4.2 Cutting Mechanism Actuator 
• Selected Motor: NEMA 17 Stepper Motor (with T8 Lead Screw) (or a 12V 100N Linear Actuator)


• Rated Torque / Force: 2kg.cm holding torque /100 N linear force (exceeds 2.1kg.cm) and (65N slicing requirement)


• Key Specs: 12V–24V DC,1.2 to 1.5A per phase, 1.8 degree step angle


• Reason for Selection: Provides high axial force and precise stroke control so the blade slices cleanly through firm fruits and stops at exact upper and lower limits.

### 7.5 Power Requirements

<img width="962" height="645" alt="Screenshot 2026-11-16 094144" src="https://github.com/user-attachments/assets/12302a27-bc05-4167-8c9b-0cfe2b26ba3d" />



##3 7.6 Adapter Selection 






### 7.7 Final selection summary





### 7.8 Safety and design notes 





### 7.9 Conclusion  






