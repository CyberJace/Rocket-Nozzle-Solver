# Rocket Nozzle CEA Solver

A python project that imports NASA CEA library to compare nozzle performances based on compressible flow, heat conditions, and pressure. 

## Features & Characteristics
* Chemical Equilibrium: By referencing given parameters such as mixture ratio and pressure that is inputted in the CEA to output specific heat ratio (equaling to constant pressure / constant volume), adiabatic temperature, molecular weight, etc.
* One-dimensional Compressible Flow Computation: Determines each area of a variety of nozzles' endpoints, calculates parameters that result from outside nozzle, and pressure thrust that expands based on expansion ratio.
* Trade Study: Calculates specific impulse and net thrust to visually represent a comparison of several nozzle expansion ratios on a graph. 

## Citations
* [RocketCEA](https://github.com/sonofeft/RocketCEA): Developed by Charlie Taylor
* [NumPy](https://numpy.org/doc/): Vectorization and transforming expansion ratios to discrete counterparts
* [SciPy](https://docs.scipy.org/doc/scipy/): Responsible for numerical integration and root-finding syntax.
* [Matplotlib](https://matplotlib.org/stable/users/index.html): Responsible for a plotted trade-study that displays Specific Impulse and Net Thrust as dual y-axes and expansion ratios as x-axis.
* Python syntax and debugging (based on structure, parameters, and outline chosen by the author) were drafted by Gemini AI.
* Topic directed, revised for errors, method frameworks structured, how visual representations would be presented, confirmed by other sources, and overall verified through running tests by me.
* [Design of Liquid Propellant Rocket Engines Second Edition](https://ntrs.nasa.gov/api/citations/19710019929/downloads/19710019929.pdf): confirmed mathematical formulas for thrust force, exit velocity, and specific heat ratio within the written syntax.

## Tests
* Successful run
* Results Example:
  * --- Running Analysis: LOX / CH4 ---
  * [SUCCESS] Performance trade plot saved: outputs\lox_ch4_sea_level.png
  * Chamber temperature (Tc): 6080.40 K
  * Mean Molecular Weight (MW): 1.15 g/mol
  * Throat Area (A*): 3746.06 cm^2
 
<img width="766" height="467" alt="image" src="https://github.com/user-attachments/assets/5c13a6cf-3d0f-4ae5-915e-5cf93d7d3b18" />

* Disclaimer:
  * This execution proves the syntax function and accurately exhibits 1D compressible flow across chemical equilibrium and expansion ratios, however does not automatically verify a vehicle is qualified for overall real-world flight under the limit of 1D gas assumptions.
 
## Quick Start

Run **Rocket Nozzle CEA Solver** using terminal/command prompt

### 1. Download ZIP Folder
Download, extract ZIP, and go to the folder of the project in files.

### 2. Activating a Virtual Environment
* Windows (Command Prompt):
  * python -m venv venv
  * venv\Scripts\activate
* Linux (Command Prompt):
  * python3 -m venv venv
  * source venv/bin/activate

### 3. Installing Dependencies/Packages
pip install -r requirements.txt

### 4. Execute Main & Display Image of Trade Study
* python main.py
* start outputs\lox_ch4_sea_level.png



