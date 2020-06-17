# Using the StepVorschub

## Top level usage:
1. Select mode of operation: Feed, Thread metric or Thread imperial
2. Set value per spindle turn. (Feed: mm/U, Thread metric: mm/U, Thread imperial: TPI)
3. Setup the lathe gears. (Select towbar or leadscrew, ...)
4. Start turning.

## Menu handling:
* Turning the encoder will change the selected (>) menu entry. 
* A short button press will select the menu entry.
* At a menu entry turning the encoder will change the shown value.
* A short button press will switch the increment / decrement of an encoder step. (Step width: 1.0 -> 0.1 -> 0.01 -> 1.0)
* A long button press (> 1 sec.) will switch back to the main menu.
* If you enter the "Limit" menu accidentally, use the "Return" item.
* You can't change the value anymore if you enter the "Limit" menu one time. Exit to the main menu and reenter it.

### If you want to use the motion limit function with one stop only:
* Make the first movement with the feed / thread function and stop the spindle manually at the position of your choice.
* Two short button presses will switch to the "Limit" menu.
* Select the "1. Limit" by selecting it and a short press.
* Every time the stepper reaches this position again it will stop here.
* To delete the limits or to change the value, you have to go into the "Main" menu.

### If you want to use the motion limit function with two stops:
* For the first limit do the instruction from above.
* Make a second movement with the feed / thread function. Again with manual stopping the spindle.
* Two short button presses will switch to the "Limit" menu again.
* Select the "2. Limit" by selecting it and a short press.
* Every time the stepper reaches one of the both positions it will stop there.
* To delete the limits or to change the value, you have to go into the "Main" menu.