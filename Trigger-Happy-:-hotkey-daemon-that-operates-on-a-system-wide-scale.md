
Source: https://github.com/wertarbyte/triggerhappy/blob/master/thd.pod  
Sample: https://github.com/wertarbyte/triggerhappy/blob/master/triggerhappy.conf.examples  

### Setting Configuration  
System Configuration: /etc/triggerhappy/triggers.d/multimedia_keys.conf  
User Configuration: /userdata/system/configs/multimedia_keys.conf  
```
BTN_MODE+BTN_TL2 0 /etc/init.d/S31emulationstation stop # button pressed
BTN_MODE+BTN_TL2 1 /etc/init.d/S31emulationstation stop # button released
BTN_MODE+BTN_TR2 0 /etc/init.d/S31emulationstation restart # button pressed
BTN_MODE+BTN_TL2 1 /etc/init.d/S31emulationstation restart # button released
```
Key events carry the value 1 for a key being pressed and transmit the payload 0 when it is released; holding the key down constantly yields events with a value of 2.

### Trace input event
`thd --dump /dev/input/event*`
