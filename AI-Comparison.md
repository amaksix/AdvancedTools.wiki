# AI comparison test
There are multiple types of AI agents available, which are:
* Simple Reflex Agent
* Model-based reflex agent
* Goal-based agents
* Utility-based agent
* Learning agent
For this Assigment was used Utility-based agent. Utility based agent is based on succes measurmen. Utility-based agent act based not only goals but also the best way to achieve the goal.The Utility-based agent is useful when there are multiple possible alternatives, and an agent has to choose in order to perform the best action.The utility function maps each state to a real number to check how efficiently each action achieves the goals. For this assigment was used game called Smart Boats. 
## Evaluation Proposal:
Compare the Ai utility performance of a new Pirate agent that can destroy other pirate ships , that will also have random size and weight,
and agent with bigger size and weight has higher percentage of destroying other pirate ship but not 100% and getting points for that,
to and old Pirate agend that cannot destroy other pirate boats in the basic SmartBoats game in Unity.
* Types of AI agents https://www.javatpoint.com/types-of-ai-agents
* Agents in Artificial Intelligence https://www.geeksforgeeks.org/agents-artificial-intelligence/
## Performing the tests
To make sure that that data are more accurate, it was decided to make for base pirate and for new version of the Pirate ship 3 runs each to get 100 genes.
After running all the simulations, now it is possible to show how pirate behaviour changed from base to upgraded version. 
So at the beggining want to show how what updated pirated preferred to get points on against basic pirates. 

![](https://github.com/amaksix/AdvancedTools/blob/main/57657567.PNG)

From this chart we can see, that amount of collected boxes stays same for updated and Base pirate, how ever updated pirate, prefer to kill a bit less of boats and try to hunt a bit of other pirates. 

## Utility weight of pirate
![](https://github.com/amaksix/AdvancedTools/blob/main/EnemyWeight.PNG)

As weight in utility of other pirates are changing over the time, here is end results of 100th gene of each simulation. As you can see Updated pirate gives a bit more value to this then base pirate, which means as we could see from previous chart as well, that updatedPirate gives to other pirates a little bit more attention than base pirate.

## End results
Now most interesting part is how this ended up with final results of pirates. 
![](https://github.com/amaksix/AdvancedTools/blob/main/TotalScores.PNG)

as we can see updated pirate in the end is gaining more points that base pirate, so in the end, better final result was showed buy updated pirate.
Also was nex two grapth will show that updated pirates are doin better on average in every generation.
![](https://github.com/amaksix/AdvancedTools/blob/main/ScoresPerRound.PNG) 
![](https://github.com/amaksix/AdvancedTools/blob/main/AveragePoints.PNG)
