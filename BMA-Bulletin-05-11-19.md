# Preproduction testing results #

The upcoming release will bundle the compiled CLI tool for analysis. One analysis however does not work- the "Attractors" engine that can be used to characterise asynchronous models. This had been disabled as it relies on an external library (CUDD) whose license is unclear. 

Ben followed this up, finding that the tool is not available through package managers, but is shared under a permissive license so a binary will be bundled in the github library to enable attractor analysis in future.

Release is planned for start of next week.

# Build process #

Work continued to enable build of BMA using dotnetcore/dotnetstandard. This is necessary as it will enable compilation on Mac/Linux in future, and in the immediate term it helps update the website to use azure functions 2.0. The computational service (distinct from the graphical front end) will be released in December using AF2.0. We would hope to release new versions of the offline application in Spring.

Work continues on identifying a suitable new package manager.