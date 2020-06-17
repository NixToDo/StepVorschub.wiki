# Theory of operation
## Spindle turn to stepper pulses
The spindle encoder generates pulses on its turn. Only the pulses of channel "A" will be used as an clock for the ATmega Timer 1.<br/>
With a selected pitch, known "Steps per milimeter" and "Encoder pulses per turn" values the controller knows after how many encoder pulses he have to generate a stepper pulse.<br/>

Example:<br/>
"One step every x encoder pulses" = "Encoder pulses per turn" / ("Steps per milimeter" * "Pitch in milimeter")<br/>
`11.7188 = 25000 / (2133.333 * 1.0mm)`<br/>

Due to the fact that we can't count fractions of a decimal, we generate the stepper puls after "11" encoder pulses and add the rest (0.7188) to a variable. If this variable rises above "1.0" we generate the next stepper puls after "12" encoder pules instead of "11". The variable will be reduced by "1.0" and a given rest will be corrected on future steps.

The direction of the spindle turn (forward or reverse) is only needed for changing the direction of the stepper motor and the limit function (position counting). It will be sensed by pin change interrupts of "A" and "B" encoder pulses at the beginning of the spindle motion. Also a spindle stop will be sensed.

### Stepper acceleration
Due to this "hard" relationship there is no additionaly acceleration or deceleration of the stepper motor. It has to follow the requested position and accelerations. If the spindle startup to the desired speed is to fast the stepper may loose steps. Start / stop the spindle at lower speeds and change them slowly afterwards.

## Limit function
Every stepper pulse generated will be counted. (Plus to the right, minus to the left)
At the time the first limit was set, this counter was cleared to zero. For the second limit the current value was saved.
If a limit was reached the output of stepper pulses was switched off immediately. Internaly all counting will be done without interruption.