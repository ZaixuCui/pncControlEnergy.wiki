Welcome to the pncControlEnergy wiki!

## Abstract: 
Executive function develops rapidly during adolescence, and failures of executive function are associated with both risk-taking behaviors and psychopathology. However, it remains relatively unknown how structural brain networks mature during this critical period to facilitate energetically demanding transitions to activate the fronto-parietal system, which is critical for executive function. In a sample of 946 human youths (ages 8-23 yr) who completed diffusion imaging as part of the Philadelphia Neurodevelopment Cohort, we capitalized upon recent advances in linear dynamical network control, which combine the structural network and simulated brain activation in one framework.  Using this framework, we calculated the energetic cost necessary to activate the fronto-parietal system through the distributed control of multiple brain regions given the existing structural network topology. We found that the energy required to activate the fronto-parietal system declined with development, and the multivariate pattern of regional energetic cost contains sufficient information to accurately predict previously unseen individuals’ brain maturity. Finally, participants with better performance on executive tasks had required less energy in the bilateral cingulate cortex to reach the fronto-parietal activation target. Our results reveal a mechanism by which structural networks develop during adolescence to facilitate the instantiation of activation states necessary for executive function with lower theoretical energetic cost. 

## Run the codes according to the order:

### 1st_SubjectFilter.R: 
Selecting our sample (i.e., 946 subjects). 

### 2nd_Matrix_Extraction_Remove_BrainStem.m 
Copying probabilistic matrices and removing the 192th region (i.e., lateraloccipital_2_L) from the matrix for all 946 subjects, resulting in a 232*232 matrix for each subject. We removed this region because it was missing in 18 subjects' brain parcellation map. 

### 3th_BehaviorExtract.m 
```We extracted the demographics, total brain volume, head motion during diffusion scanning and executive function performance.``` 

### 4rd_Energy_Calculation: 
Matlab codes to calculate the control energy. Fronto-parietal system activation, which was specified a priori (Yeo et al., 2011, J Neurophysioi), was used as all subjects' target state. Connection probabilistic matrices based on FSL's probabilistic tractography were used, which allowed us to model up to two crossing fibers per voxel compared to tensor-based deterministic approaches (Behrens et al., Nature Neuroscience, 2003; Behrens et al., NeuroImage, 2007; Graham et al., NeuroImage, 2018; Gong et al., Cerebral Cortex, 2009). 

### 5th_Energy_CompareToNullNetworks.R
Comparing the control energy with real networks to those obtained from the corresponding null networks at whole brain average level. 
<br>&emsp; ```We hypothesized that the real brain network need less energy compared to the null network, because of the optimised topological structure.```

### 6th_NetworkStrength.m
Extracting the regional nodal connectivity strength and total network strength of the probabilistic network.

### 7th_Energy_AgeCognitionEffects.R
Age and cognition effects of control energy to activate fronto-parietal system at whole-brain, Yeo system and nodal level across all subjects. Generalized additive model, which assesses a penalty with increasing nonlinearity to avoid overfitting the data, was used for statistics, because age effect is non-linear.

### 8th_MediationAnalysis
Having identified a significant relationship between control energy in the bilateral middle cingulate cortex and both age and executive function, we conducted mediation analyses to investigate the extent to which control energy accounted for the association between age and executive function.

### 9th_AgeEffects_Validation
Controlling for confounding factors

### 10th_PredictAge
Individualized prediction of brain maturity using the pattern of whole-brain control energy.

## Note:
g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization when calculating all subjects' energy metrics. I recommend to set path /data/jux/BBL/projects/pncControlEnergy/scripts/MatlabToolbox/PANDA_1.3.1_64. g_ls.m and PSOM are included in this folder.
