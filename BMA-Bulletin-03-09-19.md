Two topics came up this week;
 
User feedback on new design, and ongoing plans

Build process progress
 
# General notes
 
Nikita will be away over the next two weeks whilst lecturing in Armenia. He will still be partially available, and on his return will implement any design features that arise from feedback. We still aim for a late September/early October production release.
 
# Feedback
 
User feedback on the new interface has been positive. The sole specific problem that has been raised was the colour of the interactions, and this has been raised with Nicole. Alongside this several users have requested a “legacy” colour mode to help migration when in the process of publishing results (i.e. for figure consistency), and this has been implemented by Nikita in the settings menu.
 
A broader issue has arisen from the need that the design be consistent across the tool. At present there are a mixture of old and new styles, and this is particularly obvious when analysing the model. Whilst it might not all be fixable in a single iteration, we plan to use the remaining design time to make graphical elements more consistent (new/refined icons, logos, colour choices) for the release. This leads to the following list of design tasks, discussed and agreed later with Nicole
 
A section on the launch page with release notes
Arrow colours
Design consistency work
Alternative icon colours (for future integration)
 
# Build process
 
Nikita continues to work on the build process. This work is necessitated by some libraries used in the build process becoming deprecated and requiring replacement (specifically, the Bower library which gathers dependencies and does the build). He has tested several alternatives and found the best approach for us is a combination of webpack and yarn (for bundling and dependency gathering respectively). Some libraries are however not available through yarn (which depends on NPM rather than paket) and is investigating how to resolve the issues.