# Hardware


# Software

## Download and install following libraries:
* For the display Adafruit SSD1306 and the top level GFX library:<br/>
https://github.com/adafruit/Adafruit_SSD1306<br/>
https://github.com/adafruit/Adafruit-GFX-Library
* For the manual quadrature encoder:<br/>
https://github.com/MajicDesigns/MD_REncoder
* For debouncing the manual encoder push button:<br/>
https://github.com/thomasfredericks/Bounce2

## Compile and download:
* Load the StepVorschub.ino into the Arduino IDE.
* Edit the settings to your needs.
* Compile and download it.

## Hardcoded software settings:
* SENC_PULSES_PER_TURN: How many pulses per turn your spindle encoder have.
* STEPS_MM_TOWBAR: How many steps should be generated for 1 mm travel with the towbar.
* STEPS_MM_LEADSCREW: How many steps should be generated for 1 mm travel with the leadscrew.
* MAX_STEIGUNG: Maximum allowed increment per turn. (mm / U)
* MAX_TPI: Maximum allowed increment per Inch. (TPI)
* float Vorschub = 0.1; Startup value after power on. (Feed menu)
* float Gewinde = 1.0; Startup value after power on. (Metric thread menu)
* uint8_t TPI = 20; Startup value after power on. (Imperial thread menu)