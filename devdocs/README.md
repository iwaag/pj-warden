# warden — devdocs

Workflow definitions of warden live in [workflows/](workflows/). Run records are not part of this repository.
`recover` and `coordinate` runs have no working copy and commit nothing; their outcomes are kept by WFE's run records
(`agdev core run show`), and the run folder of a finished run is deleted by WFE about a day after its record last changed.
What must last goes into the project's own files before the run ends.
