# MOTOR SIZING:
Weight of the stick is =18g .

Made up of plastic material

### Force required for the movement of the stick is 
F=mg

F=18 * 9.8 * 0.001

F=0.1764N




F=0.176/9.8



F=0.018kg




Radius of the stick=0.5cm

### Torque, T=F*r
                T = 0.018*0.5
                T = 0.009kg cm
### Net torque=T*factor of safety
                   T' = 0.009*1.2
                   T' = 0.0108kg cm
## The required torque can be obtained from 1.2kg cm servo motor  i.e. Tower pro SG 90 

# BATTERY SIZING:
|Component|Current drawn(mA)|No. of units used|Total current(mA)|
|---------|-----------------|-----------------|-----------------|
|Servo motor|650|2|1300|
|Arduino UNO|100|1|100|
|Piezo buzzer|30|1|30|
|Push buttons|300|6|1800|
|Total|||3230|

We need the bot to run for 1hr.

Battery Requirement= current * time= 3230 * 1= 3230mAh

## Factor of Safety:
|Component|Total current(mA)|
|---------|-----------------|
|Servo motor|1560|
|Arduino UNO|120|
|Piezo buzzer|36|
|Push buttons|2160|
|Total current rating|3876|

We need the bot to run for 1hr.

Battery Requirement= current * time= 3876 * 1= 3876mAh

## Battery required is 5V, 4 Ah


