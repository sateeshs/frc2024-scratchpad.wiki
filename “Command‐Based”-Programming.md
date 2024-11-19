d-based library allow users to define desired robot behaviors while minimizing the amount of iteration-by-iteration robot logic that they must write. For example, in the command-based program, a user can specify that “the robot should perform an action when a condition is true” (note the use of a [lambda](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html#lambda-expressions-java)):

## Subsystems and Commands[](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html#subsystems-and-commands "Link to this heading")

![image of subsystems and commands](https://docs.wpilib.org/en/stable/_images/subsystems-and-commands.drawio.svg)

The command-based pattern is based around two core abstractions: **commands**, and **subsystems.**

**Commands** represent actions the robot can take. Commands run when scheduled, until they are interrupted or their end condition is met. Commands are very recursively composable: commands can be composed to accomplish more-complicated tasks. See [Commands](https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html#commands) for more info.

**Subsystems** represent independently-controlled collections of robot hardware (such as motor controllers, sensors, pneumatic actuators, etc.) that operate together. Subsystems back the resource-management system of command-based: only one command can use a given subsystem at the same time. Subsystems allow users to “hide” the internal complexity of their actual hardware from the rest of their code - this both simplifies the rest of the robot code, and allows changes to the internal details of a subsystem’s hardware without also changing the rest of the robot code.

## How Commands Are Run[](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html#how-commands-are-run "Link to this heading")

Note

For a more detailed explanation, see [The Command Scheduler](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-scheduler.html).

Commands are run by the `CommandScheduler` ([Java](https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj2/command/CommandScheduler.html), [C++](https://github.wpilib.org/allwpilib/docs/release/cpp/classfrc2_1_1_command_scheduler.html), [`Python`](https://robotpy.readthedocs.io/projects/commands-v2/en/stable/commands2/CommandScheduler.html#commands2.CommandScheduler "(in RobotPy Commands v2 v2024.3)")) singleton, which polls triggers (such as buttons) for commands to schedule, preventing resource conflicts, and executing scheduled commands. The scheduler’s `run()` method must be called; it is generally recommended to call it from the `robotPeriodic()` method of the `Robot` class, which is run at a default frequency of 50Hz (once every 20ms).

Multiple commands can run concurrently, as long as they do not require the same resources on the robot. Resource management is handled on a per-subsystem basis: commands specify which subsystems they interact with, and the scheduler will ensure that no more more than one command requiring a given subsystem is scheduled at a time. This ensures that, for example, users will not end up with two different pieces of code attempting to set the same motor controller to different output values.

## Command Compositions[](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html#command-compositions "Link to this heading")

It is often desirable to build complex commands from simple pieces. This is achievable by creating a [composition](https://docs.wpilib.org/en/stable/docs/software/frc-glossary.html#term-composition) of commands. The command-based library provides several types of [command compositions](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html) for teams to use, and users may write their own. As command compositions are commands themselves, they may be used in a [recursive composition](https://docs.wpilib.org/en/stable/docs/software/frc-glossary.html#term-recursive-composition). That is to say - one can create a command compositions from multiple command compositions. This provides an extremely powerful way of building complex robot actions from simple components.