# Report
Below are some results for the Checkers game with implemented intelligent agents. At this time not all agents are implemented so not all results are available.

## Testing Methods
### Timing
Timing the simulation is done by hand with a stopwatch, archaic as it is (expected variance ~0.05sec).

### Scoring/Outcomes
Agent scores and outcomes are as reported by the application. The Score is the amount of wins each agent gets, the outcome is whether one agent scores higher than the other.

### Sample Size
Sample size is a small 10 runs, while the application evaluates 100.

## Stochastic Agent
![score per run](https://github.com/ccfortenberry/uaf_cs405/blob/master/hw1_games/hw1_images/Score_per_run.png)![outcomes](https://github.com/ccfortenberry/uaf_cs405/blob/master/hw1_games/hw1_images/Outcomes.png)  
More often than not the application will produce outcomes that completely favor one team over the other. This shows that although the agent will pick random moves, it won't miss an obvious win if it can take one.

![time per run](https://github.com/ccfortenberry/uaf_cs405/blob/master/hw1_games/hw1_images/Time_per_run.png)  
According to this graph time follows a linear increasing trend when subsequent runs show that it depends on the randomness of the agents. Average time comes out to around 1.3 seconds.