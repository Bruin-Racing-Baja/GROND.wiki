![GROND_Architecture](https://user-images.githubusercontent.com/39443437/180621476-af113191-d3f4-4441-b343-ae7b65da6c42.png)
The architecture for the code should be roughly set up as seen above
Properties within (parenthesis) are most useful for debugging and design, not necessarily needed for basic operation
Control function inputs:
1. Wheel geartooth sensor -> Wheel speed
2. Engine geartooth sensor -> Engine speed
3. ODrive -> (Bus voltage, current draw)
4. Cooling -> Part temperature
> Note that cooling may switch to be a totally internal system with a separate microcontroller to handle all decisions for the cooling system. It may or may not connect to the main microcontroller to report data
5. Actuator -> (Estop switches, Actuator Velocity, Encoder Position)
Control function outputs:
1. Actuator -> New desired actuator speed
2. Cooling -> New desired fan speed
3. Logging -> All collected data, some transient variables, all outputs