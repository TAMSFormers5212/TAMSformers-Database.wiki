# FRC Programming Introduction

## Getting Started

Programming in FRC is both one of the most important parts of elevating a team's performance and also one of the most overlooked as a place for potential improvement. As a result, it is incredibly important to not only get programming done well, but also fast and effectively. 

The standard programming library for FRC is WPILIB. WPILIB is an open source project originally started at Worchester Polytechnic Institute and has since been expanded upon greatly by various members of the FRC community. 

[Follow the installation docs here.](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) We suggest installing a new copy of vscode to keep your other C++ projects for class separate from your FRC stuff. 

We also use several third-party libraries for additional functionality. [Here's how to install them](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#rd-party-libraries). Every year, WPILIB is updated as are the vendor libraries, so you'll have to do a fresh install every year. 

[Kauai Labs (NavX)](https://pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/c/)
[REVLib](https://docs.revrobotics.com/brushless/spark-flex/revlib#c++-and-java-installation)
[PathPlanner](https://pathplanner.dev/pplib-getting-started.html)

There are a couple more that we either might use or are thinking of using. 

[CTRE Phoenix](https://docs.ctr-electronics.com)
[PhotonVision](https://docs.photonvision.org/en/latest/docs/programming/photonlib/adding-vendordep.html)
[ChoreoLib](https://sleipnirgroup.github.io/Choreo/choreolib/installation/)
[Playing With Fusion](https://www.playingwithfusion.com/docview.php?docid=1205)
[Redux Robotics](https://docs.reduxrobotics.com/reduxlib)

---

### Why do we use C++?

FRC robots are controlled using a reconfigurable robotics controller called the Roborio. You can think of it like a fancy Arduino, and similarly to an Arduino, the Roborio is limited in terms of its processing power and memory. As a result, it is beneficial to write code that compiles and executes quickly and efficiently. Java, despite being widely used in FRC due to its ease of use and speed to learn, is not a overly efficient language. C++, in contrast, is designed for efficient code execution as a lower level language than Java and has compilers which further optimize code during compilation. 

It's also what UNT teaches, so that's the main reason. 


### Further Reading:

[1771's C++ Crash Course](https://github.com/team1771/crash-course/wiki)



## Next: [Beginner Programming]
