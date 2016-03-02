### Toy example
The first example can be run by using 
```
python run_toy_env
```
This example uses the environment defined in Toy_env.py. It consists in buying or selling goods given a price pattern. The price pattern is made by repeating the following signal plus a random constant between 0 and 3:
<div align="center">
<img src="https://github.com/VinF/General_Deep_Q_RL/blob/master/Images/plot_toy_example_signal.png" alt="Toy example"  width="250" />
</div>

After ten epochs, the following graph is obtained:
<div align="center">
<img src="https://github.com/VinF/General_Deep_Q_RL/blob/master/Images/plot_toy_example.png" width="250" alt="Toy example">
</div>

In this graph, you can see that the agent has successfully learned after 10 epochs to take advantage of the price pattern to buy when it is low and to sell when it is high. This example is of course easy due to the fact that the patterns are very systematic which allows the agent to successfuly learn it. It is important to note that the results shown are made on a validation set that is different from the training and you can see the expected behaviour of buying at time step 7 and 16 (Because in average this will allow to make profit)