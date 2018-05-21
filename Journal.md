# Journal
This page contains a weekly journal, summarising what we have done throughout the weeks. 

## Week eighteen
Downloaded an even larger data set, with roughly 3000 additional viruses.  They cluster together fairly well, but we observe the same patterns as in our (now) medium-sized data set, namely that some Adenoviridae and Herpesviridae cluster together rather than the entire Herpesviridae cluster together.

### For week nineteen
* Report

## Week seventeen
Improved host parsing of viruses.  Implemented sensitivity and specificity for the clustering output.  Created a table with the largest 6 clusters with #families and #hosts.  Investigated alignment based clustering algorithms: dnaclust (segmentation fault), Swarm (unable to allocate enough memory), vsearch (implements uclust, takes 7.5h to run), SlideSort (floating point exception), vmatch (runs with smaller error rates). 

### For week eighteen
* Report

## Week sixteen
Focused a lot on the report.  Attended writing seminar 2, where we peer-reviewed another group's report.  Agreed with Alexander that a simpler distance function which works better is interesting enough.  Plotted the distance metrics vs the number of parameters to figure out if there is a critical point for the number of parameters.  Produced some more plots with various interesting data.

### For week seventeen
* Report
* Metrics: if both in the same class and the same cluster, that's good, other permutations give false/true positives/negatives. See Proclust 2002 paper.
* Produce a table with the x largest clusters with the #families and #hosts, along with bar charts of which they are in each row.
* dnaclust, uclust, slidesort.

## Week fifteen
We added sequence length to the distance plots, in order to verify that the distance calculations aren't biased towards sequence length.  Implemented a new distance function for VLMCs, published in a paper 2017, which behaves worse than both our distance functions unless a constant is tuned towards only counting the intersection of states, at which point it behaves about as well as our distance function.  Implemented a much faster version of the average-clustering, taking the clustering time down from 90s to 1s for the larger dataset.  Extracted the dendrogram of the average-link clustering, which doesn't exactly match the phylogenetic tree, but most connections are made between data points and clusters which belong to the same family.  

### For week sixteen
* Primarily report, writing seminar 2 on Friday.
* dnaclust, uclust, slidesort.
* Adapt distance function if necessary.


## Week fourteen
We plotted our metrics against different number of clusters k, we can see that our metrics seems to increase fast at roughly k = #families in the data set.  The silouette remains pretty low, which means that the different clusters are very close to each other, which makes clustering hard in general.
We looked at clustering bacteria, plants, and viruses.  Viruses and bacteria clustered decent but far from perfect.  Plant genomes seems to be too long for us to handle, each chromosome 7-50 millions bps.  We have not succeeded in creating models of sequences that long yet.
We had similar problems when trying programs that cluster sequences.  Tested usearch, which has algorithms similar to dnaclust, but the program crashed after several hours.
We also examined how the different baltimore types clustered

### For week fifteen
* Report
* For each signature, find the closest signature and examine the difference between these signatures' sequence length
* Still want output from dnaclust, uclust, and slidesort
* Maybe examine another clustering method, Neighbour joining

## Week thirteen
Changed Daniels classifier to be able to use the number of free parameters as _parameters_ instead of using the number of terminal nodes.  Extracted a class for calculating different clustering metrics.  We plotted the distance between models with a different number of parameters trained on the same data.  It is clear that the number of parameters used for each model affects the distance calculation.  However, it is still unclear what the number of parameters should be based on.  We collected genomic sequences of 100 bacteria and 100 plants to test our current clustering implementation.

### For week fourteen
* Run our clustering procedure on a set of plants, bacteria and viruses to see if each group cluster together
* Write some on the report
* Plot metrics vs number of clusters for a given data set
* Analyze the clustering with respects to original sequence length, Baltimore type, and more?
* Examine how slidesort, uclust and dnaclust performs on our sequences


## Week twelve
Constructed a couple of artificial examples where a distance using the intersection of states doesn't work.  However, training a model on a sequence generated from such models give models where the intersection of the states works about as well as the union of the original states.  Implemented the silhouette metric for clustering.  

### For week thirteen
* Differences between models for the same species with different numbers of parameters. 
* Find trained models where the intersection fails to capture some aspect of the data.
* Focus some more on the report.
* Clustering metrics. 
* Change so the classifier generates number of parameters as the number of free parameters.


## Week eleven
Worked a lot on the introduction of the report. Came up with, and tried out, some ideas regarding the union of the Frobenius/RMSD calculation.  Made no significant progress with this.  Created more sophisticated tests which re-generates the VLMCs with increasing sequence length, and measures the Frobenius/RMSD.  Created a distance based on the Kullback-Leibler divergence of a  fixed-length sequence distribution (for instance every word up to order 10).  It has about the same values (percent genus/family) as Frobenius/RMSD.  

### For week twelve
* Construct examples for VLMCs where the intersection/union does/doesn't work well.
* Work on report-related things.
* Clustering metrics.

## Week ten
Held a halftime presentation for Alexander, Devdatt, and Peter. Prepared visualisations of the VLMCs, distance calculation, and clustering results. Also plotted the GC-difference vs the distance.

Pushed our changes to Daniel's VLMC generation code to a fork of his GitHub repository.  Also ran clang-format on that entire project.

Verified that most of the results remain the same (using the Frobenius-based distance) if we do a similar test to what Martin did (divide sequence into two parts, one 70% long, the other 30% long).

Investigate how to compute a metric on the clustering based on sequence homology. (Not implemented yet).

### For week eleven
* Report-wise, work primarily on the first part of the report.
* Figure out a way of using the union of the states in the Frobenius-based distance.
* Figure out how to properly select the parameters of the VLMC models.

## Week nine
Prepared a draft of the halftime report.

Implemented some tests for Daniel's classifier code.  In order to verify that it generates VLMCs corresponding to how we expect it to.  Also raised some questions about overfitting to the sequences.

Implemented a K-Means approach to the clustering, which seems to work fairly well.

Had a meeting with Peter and Alexander about the VLMC generation process, sequence homology, and how to deal with the problem of comparing species within the same family with large gc-content difference.


### For week ten
* Prepare half-time report/presentation
* Evaluate how sequence homology affects our results, and the clustering.
* Projection-distance function.
* Continue to try to fix a model without overfitting.


## Week eight
Confirmed that the code for "fast and adaptive variable order markov construction" is unavailable.

Fixed bugs in Daniel's VLMC generation code, and removed one early return statement.

Worked on more graph-based clustering techniques.

Figure out ways to calculate the frobenius norm with variable order markov chains (intersection of contexts or union of contexts).

Extend the length of contexts in the variable order markov chains.

### For week nine
* Finish a draft of the report.
* Establish a test suite/case for Daniel's vlmc generation.
* K-Means.
* Work on Daniel's VLMC generation process, and create better VLMCs.


## Week seven
Continued working on the report.

Looked for "fast and adaptive variable order markov construction", the other software for generating vlmcs, it seems like it is taken down from the internet.

Implemented a genetic algorithm to be used for estimating different weights for each context and/or transition.  These weights can e.g. be used when calculating the frobenius norm.

Defined two different metrics that can be used to evaluate how well a distance function or a clustering method performs.

We do not believe that Lua et. al 2013 will work very well at the moment since we are quite sure you have to weight the different contexts in some way.  We will therefore not be focusing on that algorithm right now.

### For week eight

* Try estimating weights for all transitions instead of context-specific weights.
* Continue writing report.
* Explore/think about other techniques or methods for calculating the distance.

## Week six
Continued working on the report.  Worked on Lu et al.  Went to first writing seminar.

Tried a couple of distance function ideas which didn't work out, such as scaling away parameters and using NLL as equality test.  Tried out a new form of distance calculation which estimates a VLMC and then uses the Frobenius norm to calculate the distance between the original VLMC and the estimated one.  

Gathered and evaluated how the implemented methods work for a larger dataset.

Read up on how other methods which cluster DNA sequences work.  How they cluster, and how they calculate their distances between sequences. 

### For week seven
* Go over, and work with the report
* Finishing implementing Lu et al. 2013.
* Evaluate clustering with ^.
* Look into "fast and adaptive variable order Markov construction", another software for generating VLMCs from data.
* Continue experimenting with different distance function ideas and VLMC depth/order/generation.

## Week five
Continued with the implementation of Lu et. al 2013, it is not quite finished yet.  It does not seem to be working as well as we hoped, although more evaluation is needed.

Examined transient distributions, i.e., how the ACGT-content within some window size, N, change over the sequence.  It seems to fluctuate over the generated sequences without converging to any value, although the variance around the mean was very small.

We examined the correlation between the negative log-likelihood distance (NLL) and the difference in ACGT-content.  It seems to be that the VLMCs that differ with respect to the NLL distance also differed in ACGT-content.

We also started looking more into how Dalevi et. al generates VLMCs from sequences.  We used their classifier to generate VLMCs, instead of simple higher order Markov chains, as genomic signatures.  The resulting VLMCs where either very small in size, around 6 or so nodes in the tree, or they became very large and did not have enough training data to produce reasonable probabilities for the leaves of longer contexts.

### For week six
* Go over, and work with the report
* Finishing implementing Lu et. al 2013.
* Evaluate clustering with ^.
* Look into "fast and adaptive variable order markov construction", another software for generating VLMCs from data.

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