An agent aways lies in a given environment. The environment surrounds the agent, and the agent can take actions on this environment that will change its state. At any time the environment can be observed by the agent. Its in your environment that you will define the shape of your algorithm's input space.
    
An environment can be seen as a collection of observable elements, named its *subjects*. Observing the environment at time t thus corresponds to observing each of the subject at time t: your Environment class is the place where you describe these subjects, i.e. the shape of the observations of these subjects. According to the control problem to solve, it might be useful for the agent to not only take action based on the current state of a subject 's' but rather on the last 'n_s' observations of 's', the current one included. Such a memory size (or "batch size") is also defined in your Environment class.

For instance, let an environment E be a collection of 3 subjects S1, S2, S3. S1 is the view of a given camera, S2 the view of a second camera and S3 the hour of the day. If both camera views have W * H gray-scaled pixels, and if we want to take decisions based on the last 4 frames of each camera view and on the current hours of the day, it means that the shape of the agent's input space will be [(4, W, H), (4, W, H), ()].

Furthermore, the environment can be controlled so that experiments and simulations can be carried on. For instance, an environment can be reset to an initial state when the agent wants to start a new episode. The agent can act on it (take an action on it) and ask it whether it reached a terminal state or not. However, as the actions one can take on the environment are closely related to the environment itself, these actions are defined as unique integers by your Environment class again, that should also be able to give the number of possible actions.

Finally, an environment might have different behaviors based on the mode it is in. For instance, in training mode, the environment could only modify its state according to a part of a given database, while in a validation mode it would modify its state according to the other part of this database.

All the Environment that the user want to use should inherit the Environment interface that is provided in base_classes.py.
    

* reset(self, mode):
* act(self, action, mode):
* batchDimensions(self):
* nActions(self):
* inTerminalState(self):
* observe(self):
* summarizePerformance(self, mode, test_data_set):