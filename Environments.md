The environment defines the dynamics and the reward signal that the agent observes when interacting with it.
    
An agent sees at any time-step from the environment a collection of observable elements. Observing the environment at time t thus corresponds to obtaining a punctual observation for each of these elements. According to the control problem to solve, it might be useful for the agent to not only take action based on the current punctual observation but rather on a collection of the last punctual observations. In this framework, it's in the environment that the number of each punctual observation to be considered is defined.

In this framework, we use different "modes" to allow the environment to have different dynamics and/or reward signal. For instance, in training mode, only a part of the dynamics may be available so that it is possible to see how well the agent generalizes to a slightly different one.

All the Environment that the user want to use should inherit the Environment interface that is provided in base_classes.py and defines the following methods:
    
* reset(self, mode):
* act(self, action, mode):
* batchDimensions(self):
* nActions(self):
* inTerminalState(self):
* observe(self):
* summarizePerformance(self, mode, test_data_set):

We provide in this framework the following examples on which the user can base its simulations:
* [Toy environment](https://github.com/VinF/General_Deep_Q_RL/wiki/Toy-environment)
* [Two storage devices environment](https://github.com/VinF/General_Deep_Q_RL/wiki/Two-storage-devices-environment)