WIP


# Understanding Swerve

Understanding swerve and programming it really goes in opposite directions, but you still need an understanidng before attempting to write any code for it (though libraries like YAGSL, the CTRE swerve generator, AdvantageKit swerve template, etc make it easier to do). 

Swerve is a holonomic drivetrain type which means that commanding motion with swerve does not have constraints like a non-holonomic drivtrain would have. A swerve can both translate and rotation independently and at the same time. This makes controlling the robot easy for the driver, but it introduces some hurdles for controlling the drivetrain. Careful planning of your control scheme can make it easier to program and debug later. In this case, swerve can be decomposed into 4 steps. 

1. Figure out how you want to move 
2. Determine what each module has to do
3. Command the modules to do that
4. Motors to do what they were told by modules

# Programming Swerve

Now to program a swerve drive you need to go in reverse. Starting with how to command the modules to follow swerve states. At the most basic level, motors need to follow the commands they are given. Without being sure that the motors will follow commands accurately, the system will not be stable. This is done by commanding the motors using PID controllers. Additionally, it is critical to be sure of the position of the wheel. This is done using a magnetic encoder and the encoders of the motors in the case of our SDS MK4s. 






The first step is actually two steps because the process for getting that is different in teleop and autonomous. Teleop gets joystick inputs, but in auto, path following libaries like PathPlanner are used to generate the directions for the swerve to follow paths. 

During teleop, it's a simple process of just taking in the joystick values. There you get your tanslation information from the x and y joystick values. If using a flight controller, the twist axis is used for rotation. Otherwise, if using a console type conroller, the second joystick's x axis is often used. 

Our swerve drives are made up of 4 modules which independently steer and drive a wheel. 