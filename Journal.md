# Journal
This page contains a weekly journal, summarising what we have done throughout the week.

## Week four
Implemented a clustering procedure using the log-likelihood function.  Start implementing the statistical metric space distance from Lu et. al 2013.  Had a meeting with Alexander about distance functions.  Started writing down the distance functions in the report.  

### For week five
* Finishing implementing Lu et. al 2013.
* Evaluate clustering with ^.
* Email Martin and Peter about a larger data-set, and preliminary results of the graph clustering.
* Continue thinking about other ways to measure distance. Lower-bound etc.

## Week three
Implemented parameter sampling and log-likelihood distance functions, first in python and then in cython. Created a test script which outputs all of the compared signatures, how close they are, and which families/genus they belong to.  

Read papers about HMMs, trying to find ideas for a distance function for VLMCs.  Will start implementing some of the ideas this week, primarily from Lu et. al 2013.  

### For week four
* Implement Lu et. al 2013 distance function (or variant thereof).
* Depending on the result of Lu et. al 2013 distance, implement a clustering procedure.
* Continue research on existing distance functions.
* Maybe implement the VLMCs as automatas as well as trees (may increase performance slightly).
* Write down the distance functions in the report.

## Week two
Almost finished the planning report (submitted on Monday of week three, as we felt there were some small things we wanted to improve).

Started writing a software model of the VLMCs, parse from_json and to_json, as well as transform the tree output of Dalevi's classifier program into that same json format.  Implemented a negative log-likelihood function for the VLMC as well.

Investigated how Holmudden does his comparison between the VLMCs. 

Had a meeting with Alexander where we discussed the planning report.

### For week three
* Implement the parameter based and negative log-likelihood distance functions.
* Start with HMM distance function conversion to VLMC and possibly start implementing. (During the progress of this, write down how it was made, for the report)
* Continue developing the software structure, "interfaces" for the clustering etc.

## Week one
Set up basic project structure (GitHub, sharelatex etc.).

Had a meeting with Peter and Martin. Got a more complete image of the project from the biology point of view.

Starting working on the planning report.

Received and examined the software package that Daniel Dalevi developed for creating the genomic signatures from DNA sequences.

### For week two
* Finish Planning Report.
* Think about good distance functions.
* If we receive the data, start examining it and start thinking about project structure code-wise.