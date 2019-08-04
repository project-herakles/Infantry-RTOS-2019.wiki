# What to be done for the post-exam software working

## GitHub work before new things are started

 - [x] Delete unused **Pull Request**, **Projects** and **Issues**
 - [ ] Update the **WIKI** to take down the understanding, performance, review and evaluation for this year

## *[HERO]* Double pitch motor

### Understand how the message is sent to and received from CAN devices

Finish the following TODOs from three aspects
 1. Where are the functions called
 1. Where are the relevant struct/variable/macro etc. defined
 1. How the files are organized

 - [ ] Go through the `motor.c` and understand how the motor data are set and get
 - [ ] Go through the `drv_can.c`, understand how the CAN messages are prepared, linked, **grouped** and flashed
 - [ ] Understand the protocol for **CAN** and the datasheet for **RM6020** and **RM3508** motors

### Test the direction of the two motors

 1. Limit the PID output to 0
 1. Disassembly the pitch motors
 1. Reset the CAN ID
 1. See whether the feedback from pitch 2 correspond to the one from pitch 1
 1. See whether the sign of ECD offsets are correct for both motors
 1. Reset the PID output to a low value
 1. Load the code, run the code, enable the gimbal and send the rotating commands

### Test the stepper logic

 1. De-comment the step
 1. Load the code, run it, test it and debug it

### Conduct the double motor controlling logic

 1. Assembly the motors
 1. Load the code, run it and adjust the PID

## *[Infantry]* Beautify the codes in application level

### Protect the gimbal_task variable
Within the `gimbal_task.c`, too much global and static variables are in used. Delete them or treat them as static/local ones accordingly.

### Simplify the codes and logic in `chassis_task.c` & `shoot_task.c`

## *[HERO]* Double Trigger motors testing and debugging
### Test whether it works
 - [ ] Can the two trigger motors run as we expect?
### Simplify it by deducing the new `shooter` object to one `motor` object
 - [ ] Modify the code
 - [ ] Test it

### Check why sometimes the chassis board dies?

_**TODO----TODO----TODO----TODO**_
