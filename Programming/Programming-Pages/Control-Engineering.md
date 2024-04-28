WIP

# What are controls?

For the purposes of FRC, more advanced industrial control methods are usually overkill and simple PIDF controllers are sufficient for most cases. 

### Open Loop

Open Loop control is the most simple way of controlling motors. It called open loop control because there are no feedback loops to correct for accuracy. 

### Closed Loop

Closed Loop, being the opposite of open loop, adds an element of feedback to the system to improve accuracy. 

[insert images for these]

## PID

PID controllers are the most used system for controlling motors with feedback. A PID controller computes an output using the error between the given setpoint and the motor's current state. How the controller calculates the output is based on the constants given for P, I, and D. 

### Proportional (P)

P, the propotional term, can be thought of as the power behind the PID. It returns an output as a function of a proportion of the error. 

### Integral (I)

I, the integral term, is based on the calculus term. It essentially acts as a memory of how long it has taken to reach the setpoint. It slowly builds up to add more power to the motor if the motor is not reaching the setpoint. 

Adding an I term is often unstable and isn't nessecary for most FRC mechanisms. 

### Derivative (D)

D, the derivative term, is likened to a dampening effect. It is usually added to prevent overshooting the setpoint. Though it would be possible to not overshoot by reducing P, it is beneficial for a faster mechanism. 

## Feed Forward

Unlike PID, which is a *feedBACK* controller, feed forward (FF) works in front of the mechanism in a way. While a feedback controller would need to look at the current state of the mechanism to calculate an output which lags behind, feed forward will calculate an output based on where the mechanism should be in front of the current state so that hopefully it will be more accurate when the command gets to the motor. 


# Misc Resources

### [Controls Engineering in FRC by Tyler Veness (aka calcmogul)](https://github.com/calcmogul/controls-engineering-in-frc)

Very advanced textbook of controls engineering. Most of it is too advanced to be realistically applicable in our team, but gives good explanations of key concepts. 