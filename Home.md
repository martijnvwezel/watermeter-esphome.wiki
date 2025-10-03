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
* `a_ligth`: Light measurement when the LED is ON.
* `a_dark`: Light measurement when the LED is OFF.
* `aa`: The difference between the LED ON and OFF measurements (`a_ligth- a_dark`).



## Analyzing and Setting Custom Values
To determine appropriate custom values for your sensor, follow these steps:
1. Enable debug mode.
2. Collect a series of JSON outputs in different lighting conditions.  ##todo create more clear step by step approach
3. Use the webtool to analyse the data see example code.
4. due lack of time ask openai temporarly to help! I am trying to make something in the wiki or website that does this analysis for you!

If you don't use influxdb and you don't want to install it just for debugging, then try the follwoing steps
1. Create a [file notification](https://www.home-assistant.io/integrations/file#notifications) (without a timestamp).
2. Create an automation that saves the state of the debug_json sensor to that file. Here an example

```
automation:
  - alias: muino_debug_json_logger
    mode: queued
    trigger:
      - platform: state
        entity_id: sensor.debug_json
        not_to: ['unknown', 'unavailable']
        variables:
          the_json: >
            {{ (trigger.to_state.state|to_json(ensure_ascii=True)).replace("\\", "\"") }}
    action:
      - service: notify.send_message
        data:
          # entity_id,state,last_changed
          message: "sensor.debug_json,\
                    {{ the_json }},\
                    {{ now().strftime('%Y-%m-%d %H:%M:%S.%f') }}"
        target:
          entity_id: notify.muino_debug_json
```
Now, the json is recorded in a file and all you have to do is copy that file (or parts of it) to your local computer,
add the csv header `entity_id,state,last_changed` in the first line,
and then import it in the webtool.


## Muino Calibration Webtool
* Webtool javascript/html: https://watermeter.muino.nl/data_visualiser.html   NO DATA IS SHARED
![image](https://github.com/user-attachments/assets/115f5e9e-635f-4bbb-afef-36acfe1fc397)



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






