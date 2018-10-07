We provide code to reproduce simulations and plots for our paper entitled, **Long ties accelerate noisy threshold-based contagions**, available here: http://web.mit.edu/rahimian/www/EMRS_2018_long.pdf 

# The Models

In **models.py** we implement classes for different models of contagion on networks. There are methods to generate different random graphs, simulates time series of spreading processes on them, and measure statistics of the spreading times. The basic block diagram of an agent in a network is as follows:


![agent_model](http://web.mit.edu/rahimian/www/social_contagion/contagion_agent_model.png)

The **active (0.5)** and **inactive (-0.5)** **infected (1.0)** states describe a situation where adopter agents may transition into a state where they are not effective in turning their neighboring non-adopters into adopters. We refer to this state as a **-0.5=inactive*infected** state and allow infected agents to transition back and forth between **active** and **inactive** states with probabilities **alpha** and **gamma**. We also allow a probability **delta** for infected agents to transition back into the **susceptible** state. 

# Computing spread times

The main method to compute spread time statistics is **avg_speed_of_spread()** implemented in **class contagion_model()** in **models.py**. 

## Randomly rewired cycle-power graphs

This method is used in
  
**computing_spread_time_c1_c2_interpolation.py**

**computing_spread_time_c_1_union_ER.py**

**computing_spread_time_ck_union_ER.py**

for theory simulations that measure spreading times over random graphs that are randomly rewired cycle-power graphs.

![complex_contagion_spread_mechanism](http://web.mit.edu/rahimian/www/social_contagion/mechanism_spread.png)

![rewiring_cycle_edges](http://web.mit.edu/rahimian/www/social_contagion/c1_c2_interpolation.png)

A demo of complex contagion spread over cycle-power union random graph: https://youtu.be/7WNtNc-0FHk

## Empirical network data

We measure the spread times over empirical social network data that are publically available online (linked in the paper). This is done in **measuring_spread_time_real_networks.py**. In **measuring_strcutural_properties_real_networks.py** we provide measurements for the geometric properties of these networks as well. The measured samples are saved in pkl files. The pickled samples are then collected in CSV by **dump_properties_data.py** and **dump_spreading_data.py**. The collected data is analyzed in R using **plot_spreading_times_banerjee.R**, **plot_spreading_times_cai.R**, **plot_spreading_times_chami.R** for the three data sets. The output plots are for the empirical cumulative distribution function (ECDF) of the spreading samples collected over individual villages in each dataset, as well as the aggregate ECDF over the entire data sets. We perform these measurements under various structural interventions on the original networks that include random rewiring, as well as random and triad-closing edge additions. 

![individual_ECDF_overlaid](http://web.mit.edu/rahimian/www/social_contagion/cai_time_to_spread_many_ecdfs_model_1.png)

![Overall_ECDF_overlaid](http://web.mit.edu/rahimian/www/social_contagion/cai_time_to_spread_ecdf_overall_model_1.png)


![Difference_ECDF](http://web.mit.edu/rahimian/www/social_contagion/cai_time_to_spread_many_diff_in_ecdfs_random_vs_triadic.png)