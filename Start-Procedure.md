The starting procedure of ARdrone consists of the following:

You must open 3 seperate terminals.

**T1:** run the command:

`>> roscore`

This command starts the Master Node, which provides name registration and lookup for the rest of the nodes in the ROS-Network. Having this node in the netwwork is the minimum requirement for communication between nodes, services, messages etc. in our system.

**T2:** run the command:

`>> rosrun ardrone_atonomy ardrone_driver>`

This command starts the ar_atonomy driver, which creates the library we will be using in our project.

**T3:** run the command:

`>> rusrun CDIO <node name>`

This command starts the code we have built, and runs the node specified in the code.