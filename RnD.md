# Dynamic dt selection
Basically, if the control function sees that the D term and error are increasing quickly, it sets the next control function to operate under a faster dt term. It would achieve this by either not performing certain tasks (calculating I term, logging, other things) or by taking shortcuts and queue up the work to do later (store logs to a vector, then save to sd card and write to log later). THen when in not such a high stress scenario we could try to save it to the sd card and make up for the lost time earlier.
This method wouldn't work if the interrupts are based off of a timer, as then it would be an enforced dt term. We would have to use a scheduler, which would schedule another control function run, and could choose different control functions and dt terms here.
This leads into the next research topic:
## Using a scheduler instead of a timer interrupt
More of a sub topic than its own thing
The biggest draw would be to try the dynamic dt, but it may be interesting to look into if the timer gives us a lot of trouble