The linux/mac build is a cut-down version of the main projects with Attractors and Cudd removed due to the windows dependency (implications still to be investigated).

The project can be found in the root directory as **BmaLinux/** and Contains 4 further projects. These are copies of code from the other projects to avoid the multiproject/code problem, awaiting resolution.

This directory can be copied and built elsewhere - and it was created in VS2022 to be consistent with any msbuild installations on new mac and linux installations and does not require any of the preparitory scripts that the rest of the projects need.

This has these 4 projects, in dependency order:
```
BioCheckConsoleMulti - the main executable (F#)
BioCheckAnalyzerMulti (F#) and Z3testMulti (F#)
BioCheckAnalyzerCommonMulti (C#)
```
