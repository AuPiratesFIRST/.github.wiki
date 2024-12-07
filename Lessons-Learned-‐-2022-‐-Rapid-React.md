# Navigation
* Autonomous
    * Autonomous loops.    We need to stop autonomousPeriodic() after all the commands have run once.
        * Problem being solved is the autonomous was looping and restarting when we did it this year.
    * Getting encoders working for autonomous is important.   While we can do autonomous timed, it’s far less efficient and limiting.
        * Problem being solved is that timed commands work, but less accurate.
* Commands
    * It’s important to know that isFinished() method doesn’t run when the command is interrupted.
        * Problem being solved, some commands, keep control during autonomous or triggered commands 
    * Not all commands isFinished() should return true, especially if they are continuous commands until another condition is met.
Problem being solved, some commands are interrupted or run normally.
* Command Groups
    * If using whenTimeout() method, then know that when the timer finishes it interrupts the command.   
        * Problem being solved, is whenTimeout() broke a few commands.
* Simulation is important.
    * Using the simulator allows us to detect if ports are using multiple times, saving stress when deploying and getting random errors.
    * Having a separate controller to test individual commands or methods so we’re not changing the drive team’s controls to test.
* Limelight   
    * Limelight calibration is important.   Maybe create multiple pipelines in various environments and lighting
    * Have a back up plan if the limelight isn’t tracking the target consistently.
    * Find a way to get consistent lighting so that the limelight tracks better.
* Find better ways to handle ports, deviceIds, and button configurations
    * Problem being solved, Constants.java worked pretty well, but this could have been organized a bit better.
* PID.  Need to research and understand PID (Proportional-Integral-Derivative) better.    This would help with smoothing out driving, help sensor tracking, and a lot of other issues related to consistent input. 
    * Problem being solved, jerky drivetrain and consistent limelight tracking.

# Build
* Winch designs should include a rope guide.   Here’s an design example: https://www.youtube.com/watch?v=TTC1LNRkM20
    * Problem being solved is keeping the rope from wrapping around the axle instead of the reel.
* Grappling hook design should include a way to hold the hook in place until deployment.   Keeping it from turning or coming loose is important
    * Problem being solved is losing the grappling hook before deployment.
* Gear ratio is important.    We checked the motor/gear ratio and it should have been enough.   Maybe we can look into finding, borrowing, or purchasing a force scale.   This would allow us to test the power of climbers in the shop without actually having to climb.
    * Problem being solved is the climber wasn’t strong enough to pull up the robot.   This might be solved with a different climbing system as well, but the force scale could still help us verify and calculate force.
* Keeping electronics or other sensitive equipment in an enclosure or within a secured area of the robot.
    * Problem being solved is we were hit by another robot and their intake pulled out a motor controller and a bunch of wires from our climbing system.
* CAN wiring is good, but has a fatal flaw.  Any break in the daisy chain causes all devices connected after the broken wire/device to fail.
    * Problem being solved.   When our climber motor controllers were ripped off it could have been a problem if the climber was earlier in the CAN daisy chain it could have stopped the drivetrain from working.
* An intake system should have an indexer/spindexer to feed the game pieces to the shooter or manipulator. 
    * Problem being solved, we were able to collect game pieces, but we couldn’t consistently feed those pieces to the shooter.    We had to rock the robot to get the game piece to the shooter feeder consistently.
* When the intake touches a game piece it should be in control of it from that moment on.   
    * Problem being solved, our intake was good, but it took too much time to pull the game piece into the robot for storage.
