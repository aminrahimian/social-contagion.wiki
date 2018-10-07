This page contains codes to reproduce simulations and plots for our paper entitled: "**Long ties accelerate noisy threshold-based contagions**" available here: http://web.mit.edu/rahimian/www/EMRS_2018_long.pdf 

# The Models

In **models.py** we implement classes for different models of contagion on networks. There are methods to generate different random graphs, simulates time series of spreading process on them, and measure statistics of the spreading times. The basic block diagram of an agent in a network is as follows:


![agent_model](http://web.mit.edu/rahimian/www/social_contagion/contagion_agent_model.png)



# Computing spread times on random graphs and empirical networks

The main method to compute spread time statistics is **avg_speed_of_spread()** implemented in **class contagion_model()** in **models.py**.  

 