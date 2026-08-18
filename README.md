You can combine an encoder with XCS for a 10 \times 10 maze by using the encoder to transform the local maze state into a numerical feature vector, while XCS learns a rule-based policy:
 
Maze state -> State encoder -> XCS population -> Action

Here, the encoder represents the agent’s position, local walls, and relative goal direction. XCS evolves classifiers of the form:

condition → action

For example:

#1#0#1#0#1#0#1#1 : UP

The symbols mean:

•	0: blocked or false.

•	1: free or true.

•	#: wildcard.

•	The action is one of UP, DOWN, LEFT, or RIGHT.

XCS is suitable for this task because it learns a population of condition–action rules and updates their prediction, error, and fitness values according to reinforcement-learning rewards. Maze problems have also been studied with XCS in multi-step reinforcement-learning settings
