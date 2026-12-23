# aacus260150


This documentation file was generated on 23-12-2026 by Julián Álvarez Chaia


GENERAL INFORMATION
-------------------

1. Title of Dataset: aacus260150


2. Authorship: Julián Álvarez-Chaia, Aleix Alva, Ana M. Lacasta

	Name: Julián Álvarez-Chaia
	Institution: Universitat Politècnica de Catalunya
	Email: julian.alvarez@upc.edu
	ORCID: 0009-0000-2651-1069


	Name: Aleix Alva
	Institution: Universitat Politècnica de Catalunya
	Email: aleix.alva@upc.edu
	ORCID: 0000-0001-7966-371X


	Name: Ana María Lacasta
	Institution: Universitat Politècnica de Catalunya
	Email: ana.maria.lacasta@upc.edu
	ORCID: 0000-0002-9060-6043 


DESCRIPTION
-----------

1. Dataset language: English


2. Abstract: 

The following dataset contains the results used in the article "Evaluation of the sound field over three distinct roofs using simultaneous sound pressure recordings and a finite-difference time-domain scheme" currently under review for publication in the journal Acta Acustica.

The dataset contains both simulation results of the rms pressure, insertion loss, and sound pressure levels (SPL), using a 2D-FDTD software build by the authors, and also on-site SPL measurements on the various roof configurations that were simulated. 


3. Keywords:

Green Roof - SPL variations - comfort  


4. Date of data collection (single date or date range):
2025-02-11 - 2026-12-13

5. Date of dataset publication:
23-12-26


6. Funding sources: 

7. Geographic location/s of data collection: 

41.433136177684254, 2.203642935582141, Barcelona, Catalunya, Spain

ACCESS INFORMATION
------------------

1. Creative Commons License of the dataset:
GNU Affero General Public License (AGPL)

2. Dataset DOI:


3. Related publication:
"Evaluation of the sound field over three distinct roofs using simultaneous sound pressure recordings and a finite-difference time-domain scheme". Authors : Julián Álvarez Chaia, Aleix Alva, Ana María Lacasta. In revision for publishing in the Special Issue “New Approaches and Perspectives in Building Acoustics” in Acta Acustica. 

4. Link to related datasets: 




VERSIONING AND PROVENANCE
-------------------------

1. Last modification date:2026-12-23


2. Was data derived from another source?:
No.


3. Additional related data collected that was not included in the current data package:
-

METHODOLOGICAL INFORMATION
--------------------------


1. Description of methods used for collection-generation of data: 

Simulation - Results from a python code programmaed by the authors performing a 2D-FDTD acoustic simulation. Measurement of RMS pressure in 8 points of the simulation, with and without an obstacle.

Measurements - 8 microphone array performing measurement, acquisition with a Rion DA-40 eight-channel recorder 


2. Methods for processing the data: 

Simulation - RMS pressure values of the simulation have been compared with and without the obstacle, calculating the insertion loss. It has also been computed, considering the SPL values, the difference in values in relation to the highest point of the 8-microphone array (2.00m). 


Measurments - WAV files extracted from the measurements were processed with RION own processing software. 
Simulation files were post-processed with Rion AS-70 waveform analysis software. 


3. Instrument- or software- specific information needed to interpret the data:

No specific software needed. CSV file 


4. Instruments, calibration and standards information:

Eight free-field Roga MI-17 micro-phones. Class I.
Rion DA-40 eight-channel recorder
RionAS-70 waveform analysis software.


5. Environmental or experimental conditions:

No special atmospheric influence in the results. Clear day, no rain affecting the sound pressure levels, and similar day conditions during the measurmenets.
MacOS Tahoe 26.6.2 Apple M2MAX on a MacbookPro 14'' 2023.

6. Quality-assurance procedures performed on the data:

-Experimental 

Wind noise protection on microphones
Avoidance of own generated noise 

-Simulation 

Benchmark calculations on the simulation, agreement with simplified models of insertion loss (Maekawa et al) +/- 2 dB of precision
CFL condition on the simulation to guarantee stability
PML to avoid spurious reflections on the simulation edges and corners
Precision of PPW (points per wavelength) according to the objects geometry.

FILE OVERVIEW

--------------

- Simulation results

rooftop_il_vertical.csv


- Experimental results

conv_d05.csv	conv_H10.csv	G-glass_d15.csv	G-green_d05.csv	G-green_H10.csv
conv_d10.csv	conv_H15.csv	G-glass_d20.csv	G-green_d10.csv	G-green_H15.csv
conv_d15.csv	conv_H20.csv	G-glass_H05.csv	G-green_d15.csv
conv_d20.csv	dataset.txt	G-glass_H10.csv	G-green_d20.csv
conv_H05.csv	G-glass_d10.csv	G-glass_H15.csv	G-green_H05.csv


1. Explain the file naming convention, if applicable:

For the experimental results

The following codification applies

"conv" relates to the conventional roof configuration
"G-Glass" relates to the green-Glass configuration
"G-Green" relates to the green-green configuration

The suffix of the file title relates to the position of the measurements, wethe$

As an example, when the title is, "conv_H20.csv", we are showing the data for t$

A second example would be "G-Glass_d10", where we are showing the data for the $


2. File List:

-Simulation

	Filename:rooftop_il_vertical.csv         

	Short description: Insertion Loss calculation and SPL height difference values for three different roof configurations with a simulated external source and modeling of the roof configuration in a 2D-FDTD acoustics framework. 
-Experimental
	
	Filename (for all cases, as explained before) : conv_d20.csv // G-Glass_H20.csv...etc.
	Short description: SPL levels measured in 8 simultaneous positions on three real roof configurations. 



3. Relationship between files: 

-Simulation

Just one file

-Experimental

All files are same measure campaing, but corresponed to separate recording.

4. File format: CSV



TABULAR DATA-SPECIFIC INFORMATION
---------------------------------
This section should be created for each file or dataset that requires explanation of variables (typically, tabular data). All variables should be described. Include the measurement units.]


1. File name: rooftop_il_vertical.csv  


2. Number of rows and columns: rows: 97 columns: 13


3. Variable list:
[Repeat the structure for each variable.]

	Variable name: case_choice
        Description: Choice of case of rooptopt simulation
	Measurement units or value labels: - 

	Variable name: src_y
        Description: Height of the centre of the source array
	Measurement units or value labels: m

	Variable name: freq_Hz
        Description: Central frequency studied in the simulation
	Measurement units or value labels: Hz

	Variable name: distance_m
        Description: Distance of the receiver to the floor along the vertical axis.
	Measurement units or value labels: m

	Variable name: recv_y
        Description: Absolute height of the receiver.
	Measurement units or value labels: m

	Variable name: x_m
        Description: Absolute horizontal position of the receiver 
	Measurement units or value labels: m

	Variable name: rms_with_Pa 
        Description: rms sound Pressure measured in the receiver position with the building
	Measurement units or value labels: Pa

	Variable name: rms_free_Pa
        Description: rms sound Pressure measured in the receiver position without the building
	Measurement units or value labels: Pa

	Variable name: IL_dB
        Description: Insertion Loss calculated considering with/without case for each position
	Measurement units or value labels: dB

	Variable name: dist_to_wall_m
        Description: Distance of the array of receivers to the wall 
	Measurement units or value labels:m

	Variable name: dSPL_reh_h2.00dB
        Description: Difference between levels, comparing SPL(h=2.00) to the other SPL values
	Measurement units or value labels: dB

	Variable name: ppw
        Description: points per wavelengths used in the definition of the grid of the simulation.
	Measurement units or value labels: -



1. File name: conv_H20.csv  (as an example for the "H"- or fixed height to the floor files)


2. Number of rows and columns: rows: 46 columns: 9


3. Variable list:
[Repeat the structure for each variable.]

	Variable name: freq
        Description: Value of the frequency in Hz
	Measurement units or value labels: Hz


	Variable name: d=...
        Description: Distance to the wall 
	Measurement units or value labels: m

1. File name: G-glass_d20.csv  (as an example for the "d"- or fixed distance to wall files)


2. Number of rows and columns: rows: 46 columns: 9


3. Variable list:
[Repeat the structure for each variable.]

	Variable name: freq
        Description: Value of the frequency in Hz
	Measurement units or value labels: Hz


	Variable name: h=...
        Description: Height of the measurement point
	Measurement units or value labels: m

