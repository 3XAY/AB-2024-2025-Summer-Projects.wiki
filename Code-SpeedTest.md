### What?
This Code SpeedTest is an easy way to measure how fast your code runs on your FTC robot.

***

### Why?
Sometimes, you may make code that holds up the entire thread. In those situations, you may not realize what the problem is until it's far too late and you're at a competition. Or, you might want to optimize your code so it can run faster, saving precious battery life and the Robot Controller's processing power.

***

### How?
First, make sure your program has an FtcDashboard and MultipleTelemetry object. Next, add the speedtest object like so, `SpeedTest speedtest = new SpeedTest(FtcDashboard object here, MultipleTelemetry object here);`. Then, open FTC Dashboard and you should be able to see your ticks (all time) your tickrate (all time) (ticks/second) and your tickrate (Last second). You can then use this to see how responsive your robot is and if any specific code is slowing it down.