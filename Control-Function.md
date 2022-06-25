# Scope and Functionality
The control function should operate at a relatively high level, orchestrating the different subsystems as they perform their vital moment-to-moment tasks. The tension here is that the control function will be operated with a timer based interrupt, meaning that special care must be taken as to the scope that the control function operates in. In addition, we would like it to be as high-performance as possible as having a greater frequency will increase performance dramatically (this especially helps in combating engine stall upon sudden braking). 

# Special considerations
When working on the control function, special care must be taken to keep the code clean and concise. This is essentially the heartbeat of the system, and we need it to be sleek, robust, and easy to read and understand. 
In addition, as it is being called with an interrupt, we want it to take as short a time to execute as possible.

# What causes slowdowns in the control function
Certain tasks are very cheap to perform (add, subtract, multiply) while some are very expensive (outer function calls, logging, saving SD card).
We want to experiment with a different route 