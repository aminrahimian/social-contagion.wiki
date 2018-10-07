This page contains codes to reproduce simulations and plots for our paper entitled: "**Long ties accelerate noisy threshold-based contagions**" available here: http://web.mit.edu/rahimian/www/EMRS_2018_long.pdf 

# The Models

In **models.py** we implement classes for different models of contagion on networks. There are methods to generate different random graphs, simulates time series of spreading process on them, and measure statistics of the spreading times. The basic block diagram of an agent in a network is as follows:


![agent_model](http://web.mit.edu/rahimian/www/social_contagion/contagion_agent_model.png)



# Computing spread times on random graphs and empirical networks

The main method to compute spread time statistics is **avg_speed_of_spread()** implemented in **class contagion_model()** in **models.py**. This method is used in
  
**computing_spread_time_c1_c2_interpolation.py**

**computing_spread_time_c_1_union_ER.py**

**computing_spread_time_ck_union_ER.py**

for theory simulations that measure spreading times over random graphs that are randomly rewired cycle-power graphs.

![complex_contagion_spread_mechanism](http://web.mit.edu/rahimian/www/social_contagion/mechanism_spread.png)

![rewiring_cycle_edges](http://web.mit.edu/rahimian/www/social_contagion/c1_c2_interpolation.png)

A demo of complex contagion spread over cycle-power union random graph: https://youtu.be/7WNtNc-0FHk


 