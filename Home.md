Welcome to the grbl_port_opencm3 wiki!

# **Pinout**   
The effort when choosing the pinout to be used was to get as near as possible to the arduino pinout used in GRBL, in order to be able to re-use existing and cheap shields with as few reconnection as possible. 
Still, it is possible to change the pinout by acting on the cpu map file, but taking special care to the input pins that use interrupts. For more information about these read the "Technical issues and resolution" paragraph.

## Inputs:

PC_7 <--> limit x  
PB_6 <--> limit y  
PB_0 <--> limit z  

PB_2 <--> reset  
PA_1 <--> feed hold  
PA_4 <--> cycle start/resume  
PC_0 <--> probe  
PC_3 <--> safety door  

Outputs:

PA_10 <--> step x  
PB_3  <--> step y  
PB_5  <--> step z  

PB_4  <--> direction x  
PB_10 <--> direction y  
Pa_8  <--> direction z  

PA_9  <--> stepper enable  

PA_6  <--> spindle enable/pwm  
PA_5  <--> spindle direction  

PC_1 <--> coolant_flood  
PC_2 <--> coolant_mist  

# **Technical issues and resolution**
## Non-volatile memory
## Interrupt lines and muxing

