This week three topics were discussed;

Target function import

Design and development update

Future features

# Target function import

One feature planned for the next year is the introduction of tools to import models from other formats (SBML-qual and GINML). Our initial aim was to import network topologies without target functions due to the different ways that they are expressed in BMA compared to other tools. Based on discussions around a Z3 based solution, Nikita has proposed an analytical solution for generating functions from arbitrary tables. Whilst this has similarities to approaches used in the past, it is general and expected to be quick and could be applied relatively quickly. The initial version will generate complex functions but it is hoped that there may exist algorithms for automatic simplification due to its relationship with other known approaches. He is proceeding to test and explore different features of model import.

# Design and development update

Nikita has updated the development site with some of the latest design features, and will be unifying the colour scheme and adding the new icons over the next week. Some issues came up

+ We lack the toggled versions (light on dark) of some of the new icons, though Nikita will use existing icons as a guide
+ Release notes link needs to be up front in the launch page, preferably with something user friendly (i.e. “Whats new”)
+ We will need redesigned icons for bifurcation and oscillation, and there may be an alternative use for the proposed stability testing icon

It was agreed on the call that Release notes will be put in a separate page, styled similarly to the privacy notes. The current notes will be presented at the top, and old notes available with a collapsible menu underneath. The page will also be linked from the popup button. Nikita will write the first draft notes and Ben will edit.

Ben still needs to send an updated list of publications for the page.

# Future features

Ben discussed future plans for a new analysis pop-out based on simplifying model validation. The pop out would have a list of tests which are expected to give specific results for specific constants and so can confirm the validity of the model without requiring the user manually change variables and retest. The proposed format each test would be a condition, and an analysis with result. The condition is a set of variable assignments that override the existing target functions in order to turn genes on or off. This would best be achieved by altering the ranges of variables before analysis. The tests associated with each condition would either be an existing LTL query and result (i.e. true for all, some, or none), or a stability test and optionally specific variable assignments (i.e. stable and notch=1, or bifurcates). This list of tests would be rerun whenever the user pulls out the tab so that it can be consulted as models are built and refined to ensure that the behaviour has not been broken. Ben proposed that this may be a design project rather than a technical one, as many elements already exist in the UI and could be reused to build up the queries (i.e. LTL states used to specify conditions, or variable assignments in the stable state). 

This discussion will be brought up with Nicole in the next discussion, whilst Sergey has a student who may have been considering the issue and will report back if appropriate. Ben suggested that the stability testing icon that Nicole proposed may be better for this tool, and Ben suggested that once bifurcation and oscillation icons were redesigned a new icon could take those, and a “stable” icon to make a new icon for stability testing.
