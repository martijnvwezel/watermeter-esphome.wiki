_DRAFT IN PROGRESS_

Welcome to the Watermeter-ESPHome wiki! This documentation will guide you through dealing with sensors that are unsupported, deviate from expected readings, or require specific configurations to connect unknown meters to the Muino watermeter.

# Hardcoded Zero Crossing Value
## Why Is It Needed?
In some cases, the automatic calibration for zero-crossing fails. This issue arises on unsupported sensors or even on supported meters with irregular behavior due to:
* Sensor-specific deviations.
* External factors like sudden changes in light intensity.
* Limitations in the chip’s tailored max/min detection functions for specific sensors.

To mitigate these inconsistencies, you can manually set a hardcoded value for the zero-crossing. This ensures stable operation for sensors that:
1. Fail to start up correctly.
2. Produce highly variable readings.

However, be cautious: setting a hardcoded value can cause the calibration to fail in environments where the lighting changes drastically (e.g., bright ambient light transitioning to darkness).

## Debugging and Analyzing Values
When in debug mode, the speed mode is enabled, and the system provides a JSON object with important debug values:
* `aa`: Light measurement when the LED is ON.
* `bb`: Light measurement when the LED is OFF.
* `cc`: The difference between the LED ON and OFF measurements (`aa - bb`).



## Analyzing and Setting Custom Values
To determine appropriate custom values for your sensor, follow these steps:
1. Enable debug mode.
2. Collect a series of JSON outputs in different lighting conditions.  ##todo create more clear step by step approach
3. Use the webtool to analyse the data see example code.
4. due lack of time ask openai temporarly to help! I am trying to make something in the wiki or website that does this analysis for you!

## Example code 
* Webtool javascript/html:  https://github.com/martijnvwezel/watermeter-esphome/blob/main/static/data_visualiser.html
    * save the index and then upload the history.csv
    * Soon this can also be view live, however didn't have time to link the url 

## Dealing with Inconsistencies
If you encounter sensors that:
* Produce extreme deviations in readings.
* Fail to calibrate automatically.
* Show incorrect values under fluctuating light conditions.
* daily restart is not helping the stabillity

Consider the following:
* Experiment with shielding the sensor from external light sources.
* Use debug mode to analyze the sensor’s behavior in various scenarios.

# Summary
This guide provides an approach to handle sensor deviations and failures in the Muino watermeter system. Debug mode offers insight into sensor behavior, helping you configure stable and reliable hardcoded values for unsupported or inconsistent meters. By analyzing data and adapting configurations, you can ensure robust performance even under challenging conditions.






