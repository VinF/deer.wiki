### Description
The environment simulates the behavior of an inverted pendulum. The theoretical system with its equations are as described in [Barto et al. (1983)](https://webdocs.cs.ualberta.ca/~sutton/papers/barto-sutton-anderson-83.pdf):
* A cart of mass _M_ that can move horizontally;
* A pole of mass _m_ and length _l_ attached to the cart, with &theta; in [0, -&pi;] for the lefthand plane, and [0, &pi;] for the righthand side. We are supposing that the cart is moving on a rail and the pole can go under it.

<div align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/00/Cart-pendulum.svg/2000px-Cart-pendulum.svg.png" alt="Inverted Pendulum"  width="250" />
</div> 


The goal of the agent is to balance the pole above its supporting cart (&theta; = 0), by displacing the cart left or right - thus, 2 actions are possible. To do so, the _environment_ communicates to the agent:
* A vector (position, speed, angle, angular speed);
* The reward associated to the action chosen by the agent. 

### Implementation
Our code is somewhat based on a [C](http://webdocs.cs.ualberta.ca/~sutton/book/code/pole.c) and a [Python](https://github.com/toddsifleet/inverted_pendulum) implementation of the inverted pendulum system. However, the idea here is obviosuly to solve the control problem using our framework.

The work is done in `pendulum_env.py`. The main focus is to implement `act(self, action)` which specifies how the cart-pole system behaves in response to an input action. So first, we transcript the physical laws that rule the motion of the pole and the cart. The simulation timestep of the agent is `DELTA_T = 0.02` second. But we discretize this value even further in `act(self, action)`, in order to obtain dynamics that are closer to the exact differential equations. 
Secondly, we chose the reward function as `- abs(theta)`: the agent receives 0 when the pole is standing, and a negative reward proportional to the angle otherwise.

### Results
Since a GIF is worth a thousand words: 

<div align="center">
<img src="http://vincent.francois-l.be/img_GeneralDeepQRL/output2.gif" alt="Inverted Pendulum"  width="450" />
<img src="http://vincent.francois-l.be/img_GeneralDeepQRL/output7.gif" alt="Inverted Pendulum"  width="450" />
</div> 


This is the output of the agent after respectively 20 and 70 learning epochs, with 1000 steps in each. We clearly see the final success of the agent in controlling the inverted pendulum.