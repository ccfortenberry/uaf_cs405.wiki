# Report
Below are some results for the Checkers game with implemented intelligent agents. At this time not all agents are implemented so not all results are available.

## Testing Methods
### Timing
Timing the simulation was done within the application with the Python `time` library. Both the total simulation and individual run times were recorded

### Scoring/Outcomes
Agent outcomes are as reported by the application. Scores can be counted as wins, the outcome is the percentage of wins per the simulation (ie. sample) size.

### Total Moves
Done within the application with a simple variable that is reset after every run.

### Sample Size
10 independent simulations, each simulation being 20 runs (ie. games).

## Stochastic Agent
![agent outcomes](https://github.com/ccfortenberry/uaf_cs405/blob/master/hw1_games/hw1_images/Outcomes.png)  
The stochastic agent simply makes random moves, but will go for an obvious win if possible. Based on this sample it would seem that going first would be of great benefit in a random v. random situation.

![total moves](https://github.com/ccfortenberry/uaf_cs405/blob/master/hw1_games/hw1_images/total_moves_per_run.png)  
Even though the agents were random there was not as wild of variation as I'd hoped but that maybe due to the limitations of the game itself. There does not seem to be any consistency between games, however.

![run times](https://github.com/ccfortenberry/uaf_cs405/blob/master/hw1_games/hw1_images/Time_per_run.png)  
![simulation times](https://github.com/ccfortenberry/uaf_cs405/blob/master/hw1_games/hw1_images/time_per_simulation.png)  
Upon observation of these charts the disclaimer should be made that these tests were done on two separate machines with vary different components, thus the discrepancy between the sum of the run times and the simulation times given. That being said the seemingly linear growth in the run times would suggest there is some poor optimization afoot, which is supported by the fact that each simulation after the initial simulation is indeed slower than the last (not shown in the graphs as each test was taken with a fresh launch for most consistent results).