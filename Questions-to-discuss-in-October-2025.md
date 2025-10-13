# With Mike

## Notes before the meeting of what to discuss
* HMM for seeds plus GP of tree rings, mais non? Pourquoi pas? Do we need a resource link (latent variable related to tree ring growth and/or growth since last transition for that tree)?
* HMM for seed masting: What transitions should we expect from a heuristic model: $seeds_{t} \sim seeds_{t-1}$
* How can we figure out what drives recent declines in synchrony (lack of zeros)?

## During the meeting 
We discussed adding the frost to intensity while we added summer temperature to the transition matrix
* Checked in that frost is always a negative beta (can sell as custom physiological model: negative binomial with proportional reduction due to frost, versus negative binomial regression) 
* Why did we need constraints with 3 covariates? We likely had highly correlated covariates, so it was degenerate without constraint. 
* Setting a baseline with constraints can be tricky because you end up with unequal variation below and above the constraints (say you set the baseline just a little above the constrain: then you have just a little leverage mathematically below the baseline, and infinite above), in which case it can be better to set the constraints by finding places where you have zero change -- so, likely no frost, this type of summer heat etc. (and set each baseline differently covariate using your domaine expertise).  