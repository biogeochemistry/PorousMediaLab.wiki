# Welcome to the PorousMediaLab wiki!

PorousMediaLab is the toolbox for batch and 1D reactive transport modeling in porous media aimed on easiness of use for user without computational background.

# How to use

For the examples, have a look of simulation of [freeze/thawing cycles](https://github.com/biogeochemistry/PorousMediaLab/blob/master/examples/FT_presentation_simple_3.ipynb) in saturated soil or many other examples in "examples" folder.

# Installation using pip

- Install python version 3.5 or higher ([click](https://www.python.org/downloads/));
- install Anaconda [(click)](https://www.anaconda.com/download/);
- to install the toolbox run ```pip install porousmedialab```
- in terminal run command ```jupyter notebook``` and create your model based on [these examples](https://github.com/biogeochemistry/PorousMediaLab/tree/master/examples).


# Manual installation

- Install python version 3.5 or higher ([click](https://www.python.org/downloads/));
- install Anaconda [(click)](https://www.anaconda.com/download/);
- download and unzip or clone (using git) this repository (PorousMediaLab);
- open terminal and go to the PorousMediaLab folder using ```cd``` command. If you have problems with the terminal, check this [guide](https://www.davidbaumgold.com/tutorials/command-line/);
- in terminal run command ```jupyter notebook```;
- you will see the folders of PorousMediaLab project, you can create your model based on examples in "examples" folder;

# First run

In "examples" folder you will see the models of following 1D and batch systems:

- "Batch - Titration Curve" - example of the titration of phosphoric acid with Na+
- "Batch - Calcite-Gypsum Evaporation" - example of kinetic precipitation of calcite and gypsum due to  evaporation and increased pH.
- "Batch - Evaporation and Calcite Precipitation" - example of kinetic precipitation of calcite due to  evaporation and increased pH.
- "Column - Calcite-Gypsum precipitation" - 1D model of calcite and gypsum precipitation with acid-base equilibria. 
- "Column - Freeze-Thaw" - example of organic matter degradation during freeze/thaw cycles in 1D column with changing reaction rates (Q10 factor) and boundary conditions as a function of temperature. 
- "Batch - Watson 2003" - model published in Watson, Ian A, Sascha E Oswald, K Ulrich Mayer, Youxian Wu, and Steven A Banwart. “Modeling Kinetic Processes Controlling Hydrogen and Acetate Concentrations in an Aquifer-Derived Microcosm.” Environmental Science & Technology 37, no. 17 (September 2003): 3910–19. doi:10.1021/es020242u.
- "Batch - Roden 2008" - model published in Roden, Eric E. “Microbiological Controls on Geochemical Kinetics 1: Fundamentals and Case Study on Microbial Fe(III) Oxide Reduction.” In Kinetics of Water-Rock Interaction, edited by Susan L Brantley, James D Kubicki, and Art F White, 335–415, New York, NY: Springer New York, 2008. doi:10.1007/978-0-387-73563-4_8.
- "Column - Sediment" - model of sediment published in Van Cappellen, P, and Y Wang. “Cycling of Iron and Manganese in Surface Sediments; a General Theory for the Coupled Transport and Reaction of Carbon, Oxygen, Nitrogen, Sulfur, Iron, and Manganese.” American Journal of Science 296, no. 3 (March 1, 1996): 197–243. doi:10.2475/ajs.296.3.197.