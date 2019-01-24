### About:

The LED strip we are using used 3 PWM pins, each to control the corresponding amounts of red, green, and blue.  The subsystem for the LED strip uses the method SetColorOutput() to change the color of the strip over the PWM pins.  This method is called by the command SetLEDColor.
<br/>

### Here are some reference links in case you want to read up on pulse width modulation and controlling the leds:

* http://first.wpi.edu/FRC/roborio/beta/docs/java/edu/wpi/first/wpilibj/PWM.html
   * Documentation for the PWM class
* https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/
   * Here's the tutorial that was used to convert into code for the RoboRio
* https://www.chiefdelphi.com/t/tweaking-pwm-output-period-for-dimming-leds/141079
   * A forum that is where I learned to use the setRaw() method
<br/>
<br/>
<br/>

#### Authored by 
-Mark Dannemiller