## Top level usage:
1. Select mode of operation: Feed, Thread metric or Thread imperial
2. Set value per spindle turn. (Feed: mm/U, Thread metric: mm/U, Thread imperial: TPI)
3. Setup the lathe gears. (Select towbar or leadscrew, ...)
4. Start turning.

## Menu handling:
* Turning the encoder will change the selected (>) menu entry. 
* A short button press will select the menu entry.
* At a menu entry turning the encoder will change the shown value.<br/>
**Only change the value when the spindle has stopped!**
* A short button press will switch the increment / decrement of an encoder step.<br/>
(Step width: 1.0 -> 0.1 -> 0.01 -> 1.0)
* A long button press (> 1 sec.) will switch back to the "Main" menu.
* If you want to enter the "Limit" menu, two short button presses will switch to it.
* You can't change the value anymore if you entered the "Limit" menu one time.<br/>
Exit to the main menu and reenter to be able to change the value again. The limits will be lost.

## Precaution of loosing steps
Due to "hard" relationship between encoder pulses and stepper motor step generation, you have to check the system limis befor real use! If the spindle start or stop is to fast the stepper may loose steps and the system lost its known position. Start / stop the spindle at lower speeds and change them slowly afterwards.
See [How does it work](https://github.com/NixToDo/StepVorschub/wiki/How-does-it-work%3F) for details.

## If you want to use the motion limit function with one stop only:
* Make the first movement with the feed / thread function and stop the spindle manually at the position of your choice.<br/>
If you have stoped the spindle too early you could restart it or turn it by hand. It has no influence.
* Two short button presses will switch to the "Limit" menu.
* Select the "1. Limit" by selecting it and a short press.
* Every time the stepper reaches this position again it will stop here.
* To delete this limit or to change the value, you have to go to the "Main" menu.

## If you want to use the motion limit function with two stops:
* For the first limit do the instruction from above.
* Make a second movement with the feed / thread function. Again with manual stopping the spindle.
* Two short button presses will switch to the "Limit" menu again.
* Select the "2. Limit" by selecting it and a short press.
* Every time the stepper reaches one of the both positions it will stop.
* To delete the limits or to change the value, you have to go to the "Main" menu.

### Observe restart time after stopping at a limit
If the motion stops at a limit and you leave the spindle turning for a while, nothing happen anymore.
When you stop the spindle and starts it in reverse direction, the stepper motor will not move until all turns are "reversed". Think: All spindle turns between limit stop and spindle stop have to be turned back.<br/>
Then the stepper motor starts moving as expected again.