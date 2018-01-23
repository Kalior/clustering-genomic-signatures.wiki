# Notes from meetings

## 2018-01-23. Present: Alexander, Joel, and Erik
Regarding the planning report:
* Risks: if something doesn't work (no good distance function is found), what to do in that case etc.
* No need to go into details about how the VLMCs are inferred at this point, but good for final report.
* Mention clustering procedures, maybe two sentences and a citation (mixture models, graph based).
* K-Means, the average can be replaced with a likelihood.

Regarding the distance function:
* Do literature study about HMM distance functions, something similar could maybe be used.
* Bühlman VLMC methodology 2004.
* Relative entropy, without brute force sampling of the parameters.
* Lower bound the distance, if large enough, a more accurate distance won't be needed.

Regarding programming language:
* Python should work fine.
* Cython, for C-bindings.


## 2018-01-17. Present: Peter, Martin, Joel, and Erik
Things that were discussed:
* The "scoring function" Martin used in his thesis, which was based on log-likelihood is not a good distance measure in general. This is since it shows whether two signatures are very similar, but if they are not, it does not give a meaningful value.
* Talked a bit more about the background to why the use of genomic signatures are important as opposed to handling all sequences as they are.
* Martin is going send us the software that Devdatt and Daniel have developed.
* Martin is going to send us a test-data set for us to start looking into.