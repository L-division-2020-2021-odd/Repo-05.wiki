# MOTOR SIZING:
Weight of the stick is =18g
Made up of plastic material

### Force required for the movement of the stick is 
F=mg
F=18*9.8*0.001
F=0.1764N

Radius of the stick=0.5cm

### Torque, T=F*r
                T =0.1764*0.5*0.1
                T =0.0082kg cm
### Net torque=T*factor of safety
                   T' =0.0082*1.2
                   T' =0.010584kg cm
## The required torqued can be obtained from 1.2kg cm servo motor   i.e.   SG 90 

# BATTERY SIZING:
|Component|Current drawn(mA)|No. of units used|Total current(mA)|
|---------|-----------------|-----------------|-----------------|
|Servo motor|650|2|1300|
|Arduino UNO|100|2|200|
|Piezo buzzer|30|1|30|
|Push buttons|300|6|1800|
|Total|||3330|

We need the bot to run for 2hrs.
Battery Requirement= current * time= 3330 * 2= 6660mAh
## Battery required is 5V


