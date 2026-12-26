# Relative experiments
This repository contains code for conducting experiments demonstrating the operation of optimization methods, in particular RE-AGM, EG, SIM-GDA, ALT-GDA for relative inaccuracy. This repository is intended for the JOTA journal, paper -- "On Solving Minimization and Min-Max Problems by First-Order Methods with Relative Error in Gradients".

# Tools
The repository contains tools for optimization research.

Folder src contains optimization functions and algorithms - STM and RE-AGM.

# RE-AGM
The file **NesterovCorrected/comparison_solo.ipynb** provides a way to demonstrate how random relative noise for RE-AGM works on a specific function.

# PEP (SPP with bilinear coupling)
Folder **saddle_PEP** contains code for automatic generation of quadratic Lyapunov functions to verify linear convergence of methods with relative inexactness on smooth SPP with bilinear coupling.
The code is devided into 3 ipynb notebooks corresponding to Sim-GDA, ALt-GDA and EG. The graphs can be found in the respective notebooks. We used standard semidefinite solver Mosek to solve the problems.

# Relative error empirical estimation

Experiments provided in folder **/dl_motivation**.
