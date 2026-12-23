Dataset of the simulation results

The simulation exports 
- CSV file that is updated, called rooftop_il_vertical.csv
- PNG files showing the RMS pressure at each point in dB, together with a IL plot in the receiver points. Each file is described at their name, specifying case and frequency of study. Additonally, but generally unchanged in this case, is the distance of the array of receivers "dw2" to the parapet, and "hd0" as a parameter to change the overall height of the receivers, that will remain unchanged during in this cases. 
- NPZ file that serves as caché values of the free field simulation, that can be reused by all the different cases. 

----

Regarding the sructure of the exported CSV file:

List of columns and values 

#case_choice

Takes values 1,2,3. It is related to the roof configuration. 

1 - Green/Green case
2 - Green/Glass case
3 - Conventional case

Every case defines a geometry of closed surfaces, alpha values of the surfaces, and receiver positions in the simulation.

#src_y 

Height of the centre of the source array

#freq_Hz

Central frequency studied in the simulation

Takes values, 125, 250, 500 and 1000Hz

#distance_m

Distance of the receiver to the floor along the vertical axis.
Takes 8 values 
0.25, 0.50, 0.75, 1.00, 1.25, 1.50, 1.75, 2.00 

#recv_y 

Absolute height of the receiver.

#x_m

Absolute horizontal position of the receiver 

#rms_with_Pa

rms sound Pressure measured in the receiver position with the building

#rms_free_Pa

rms sound Pressure measured in the receiver position without the building

#IL_dB

Insertion Loss calculated considering with/without case for each position
IL is defined as IL = 20*log (rms_free_Pa/rns_with_Pa)

#dist_to_wall_m

Distance of the array of receivers to the wall 

#dSPL_ref_h2.00_dB

Difference between levels, comparing SPL(h=2.00) to the other SPL values 

# ppw  - points per wavelengths used in the definition of the grid of the simulation.



