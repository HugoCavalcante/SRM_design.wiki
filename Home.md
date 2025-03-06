## Welcome to the SRM_design wiki!

This repository intents to gather tools to simulate and help in the design of solid propellant rocket motors. We can add spreadsheets, programs, or anything opensource, but the main goal is to integrate all that knowledge in a single Python script. 

### Purpose
The goal of the main script is to simulate the operation of a rocket motor given its parameters: geometry of the combustion chamber and nozzle, propellant (grain) composition and shape. This can be used to help in the design of new motors, to improve existing designs, or to validate the theory and the experimental parameters. 

### Current status
At the time of this first entry, the script can simulate (calculate the pressure, and thrust of) a few different motors/grains constructed and tested by Richard Nakka. There may be a few inconsistencies, though, as the model makes a few drastic approximations. 

### Roadmap
In the future, we would like to have the following set of features in the program:
1. Input consistency check: The program should stop and advise in case of incorrect parameters passed to it (for example: outer diameter smaller than inner diameter).
2. Output consistency check: no negative distances, areas pressures, forces should appear in the response or calculations, unless physically correct.
3. Exporting RASP .ENG file: the calculated thrust should be saved as an .eng file to be used in OpenRocket.
4. Structural limit check: the program should warn about possible mechanical failure caused by excess pressure or tension. 
5. Automated design options: the program should be configurable to calculate adequate values of parameters, for given thrust or pressure target. For example: given a desired pressure or impulse class, calculate the adequate shape of the grain (length, external and internal core diameter, presence of inhibitors), chamber (length, diameters, throat diameter), and nozzle (converging and diverging angles, exit area) to achieve the goal.



