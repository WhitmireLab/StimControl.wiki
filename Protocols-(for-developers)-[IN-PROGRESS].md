LoadTrial assumes obj.p will be a nested struct with the following layers:
```
p 
   > target device (e.g. Trigger DAQ) 
       > stimID (e.g. LED line)
           > param (e.g. duration/freq/etc.) (optional)
           > type (mandatory for DAQs, supported types are
                       'thermode', 'arbitrary', 'pwm', 
                       'trigger', 'pulse', 'sine', 'noise', 
                       'squarewave', 'combination')
           > tStart (mandatory, either 'tPre' or 'tPost')
```

DAQs accept the following fields in the stimID struct for their respective types, as well as 'Type', 'tStart', and generic arguments like RepDel and nStims:

```
pwm
   RampUp (optional, the time in ms over which to ramp up the 
            PWM's duty cycle from 0 to its DutyCycle value. 
            Must fit within Duration)
   RampDown (optional, the time in ms over which to ramp down the 
            PWM's duty cycle from its DutyCycle value to 0. 
            Must fit within Duration)
   Duration 
   Frequency
   DutyCycle
   Delay delay to start, ms

pulse
   RampUp (optional, Analog only)
   RampDown (optional, Analog only)
   Duration (ms)
   PreRampV
   PostRampV
   Amplitude
```