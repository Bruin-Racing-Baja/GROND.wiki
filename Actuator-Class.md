# Requirements
|#|Requirement|Requirement Justification|Validation|Validation Justification|
|---|---|---|---|---|
|1|The actuator class shall be able to update the speed of the actuator motor|The actuator class is how the software will interact with the physical hardware, and moving the actuator is a key functionality|Upon being given a speed, the actuator class is able to move the actuator motor at that speed||
|2|The actuator class shall report key data to the control function|The actuator will have access to key information due to its necessarily close link to the ODrive. This makes it a good way to collect data that is useful for design and debugging|The actuator class can reliably return information about the system whenever queried, and return an error value if the read is unsuccessful||
# Warnings / where problems arose previously
Make sure it 

# Initial wishlist (not updated)
Make a seperate log just for this class that prints to serial for debugging