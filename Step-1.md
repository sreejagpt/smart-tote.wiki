## Calibrating Your Light Sensor

The first step is to make sure your light sensor is sensing brightness in a predictable way in the room you are in. This is known as **calibrating**.

Your light sensor is the component at the top of your circuit. The voltage measured across it changes based on how much light is shining on it. In this step, we will make sure we understand how much voltage is measured across it when we are in **natural light**, so we can deduce if it's getting lighter or darker outside.

<img src="https://github.com/sreejagpt/smart-tote/blob/master/images/step1_sensor.jpg" alt="Light Sensor Marked On Circuit" width=250px/>

## The Task

* Copy [this skeleton code](https://github.com/sreejagpt/smart-tote/blob/master/step1/code.py) into your open `main.py` file in Mu Editor. Hit Save (Cmd+S/Ctrl+S).
* Your sensor should now start measuring the light hitting it and start sending the values to your **Gemma M0 microcontroller** to start printing out!
* To read the printed out values, click the **Serial Icon** in Mu Editor. This will open a window to the bottom of your editor where you will be able to see the voltage values being printed out.

<img src="https://github.com/sreejagpt/smart-tote/blob/master/images/step1_serial.png" alt="The Serial Icon In Mu Editor" width=500px/>

* Take a look at the printed values. Are you getting a fairly consistent reading? If so, this is the voltage measured across your light sensor in normal light. Copy this value (or an approximate average of 4-5 values) and keep it pasted somewhere for later.

* If you are getting wildly different readings, there could be something wrong with your circuit or your sensor. Go ahead and ask for help!

## All Done?

There are no visual changes at the end of this step. Your onboard LED should no longer be blinking, though. Your smart tote should look like this:

<img src="https://github.com/sreejagpt/smart-tote/blob/master/images/step1_done.JPG" alt="The Serial Icon In Mu Editor" width=500px/>

## Onward!

Now that your sensor is calibrated to the light in the room, let's move on to [Step 2](https://github.com/sreejagpt/smart-tote/wiki/Step-2)!
