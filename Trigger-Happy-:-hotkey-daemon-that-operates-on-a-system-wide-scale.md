
Source: https://github.com/wertarbyte/triggerhappy/blob/master/thd.pod  
Sample: https://github.com/wertarbyte/triggerhappy/blob/master/triggerhappy.conf.examples  

### Trace input event
`thd --dump /dev/input/event*`

### Setting Configuration  
System Configuration: /etc/triggerhappy/triggers.d/multimedia_keys.conf  
User Configuration: /userdata/system/configs/multimedia_keys.conf  
```
BTN_MODE+BTN_THUMBL    1   /etc/init.d/S31emulationstation stop
BTN_MODE+BTN_THUMBR    1   /etc/init.d/S31emulationstation start
```
Key events carry the value 0 for a key being pressed and transmit the payload 1 when it is released; holding the key down constantly yields events with a value of 2.

### Restart service
`/etc/init.d/S50triggerhappy restart`