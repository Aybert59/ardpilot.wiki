# Presentation
The Ardpilot project objective is to build an autonomous robot platform, able to locate itself within a flat, and find its way to any other location we point it to. It is designed as a versatile and experimental platform, that might serve as a base for any higher level project, for a real usage.

This whole project can be compared to [Boston Dynamics](https://www.bostondynamics.com/) platforms, which impress and inspire me so much every day. Of course, the scope of Ardpilot is much smaller than these famous models, it is kept affordable and manageable for hobbyists. For a budget limited from 200 to 400 euros, depending on the options implemented, one can build an actual mini robot, and apprehend the huge complexity of machine interaction with the real world.
## Capabilities
Currently, the following capabilities are available, or planned : 

| Moves| Details | Status |
| :---: | :--- | :--- |
| Linear moves| free move specifying a speed, optionally limiting to a distance | available |
| Constrained moves | same as above, following a compass direction, of aligning to a wall beside | available |
| Turn moves| turn on itself, or round an obstacle | available |
| | All moves stop whenever an obstacle is detected in the direction of the move | available |
