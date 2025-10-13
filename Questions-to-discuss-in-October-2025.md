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

Plotting
* Try plotting just residual (flag in Mike's code) to see how well the model is doing. 
* Years that are high masting that we do not recover (step 1: make sure they are not inside the full posterior of this heavy tailed model): Try plotting just (only) the high masting year we use. (Don't look at marginal tail quantile plot, they miss correlations between years - though nothing can fix that, and -- fixable -- they focus on 90% and miss the heavy tail...). Use the MCMC error plot with a line for the data. 
* Years that are high masting that we do not recover (step 2: check that they are not weird climate years): Mike is more worried about these 'missed' years (high masting we got wrong) because of the climate in the model, because climate has a lot of weird stuff going on. So, if we can check years we're missing on masting we may see some weird climate covariates we could check on (including climate interactions). 
* For synchrony visualization: See below.

## Horrible prediction mistake to avoid!
* We did avoid this, but for posterity: When you make predictions of the states, be sure to use the joint probability -- not taking individual predictions and averaging them. 

## Recent declines in synchrony -- can we diagnose the drivers?

Visualization -- looking at our current across all trees synchrony plot:

Step 1: Is it the trees doing different things or poor predictions for each tree
* For asynchrony, you cannot tell if it's due to poor predictions for each tree, or tree to tree variability (you could look for this by doing the same plot for each tree) ... 
* Could maybe try to do this together by using jitter to show all the trees in one year. But Mike thinks doing two plots would be best, and group by geographic region or places where the climate is most similar. 
* Maybe start with stand-level plots of the synchrony and order by MAT?

Step 2 (if trees are heterogeneous: each tree doing something different, not just poor predictions)
* Look at the transition matrix for every tree in every year 'and slice and dice that' such as ... 
* Histogram of posterior means/medians/tail quantiles. 
* Do you look at the current state or condition on the previous state?
* It will be difficult to numerically quantify what drives the lower synchrony in recent years ... but you should be able to visualize if there is multi-modality and if there is, what is up with the multi-modality?
* You hope maybe you see some trees in a special place doing something weird. Check what new stands show up over time. 
* Organize trees by stand and organize stands by MAT or such?
* Check for consistency in tree sampling every year. 

If you really want to get fancy: Take all your samples in the interesting years and for each tree get the the state trajectory and overlay all of them in a interactive visualization that lets you turn on and off trees. But could be a pain.  

Side note: We don't really expect poorer predictions, unless the HMM becomes less adequate in later years (e.g., the gap between masting and non-masting states becomes smaller). 

## HMM for seed masting -- heuristic model
What transitions should we expect from a heuristic model: $seeds_{t} \sim seeds_{t-1}$?
* This heuristic model assumes that every year seeds put out the same number of model depending on resources -- this is a very resource constraint model -- you're not in the same space with an HMM 

* Generative model is that every year you get so much (latent) energy and your observed seeds somewhat represent what energy you got. Or you build in the reality that you could devote it to seeds or something else. 
* You would have a mu_{non-masting}, and mu_{masting} -- mu_masting would depend on the resource level, but even with tree rings, you don't know the upper bound of resource -- you just have the growth and reproduction output
* We didn't have time to show Mike our heuristic model (because it did not seem that useful really)

## Combining the models ...
* Are there cases you can look for that suggest a trade-off? If you grow less every time you mast, then it suggests you do allocate to reproduction at the expense of the growth (trade-off). If you mast and grow a lot, seems like maybe you're not resource-constrained. Mike says if you do the joint model for the two different resource worlds, you end up in a state where you cannot tell them apart.  
* We think you can come up with an upper bound from some model of total photosynthesis (but Mike thinks maybe you don't have the right data to answer the question -- go get different data)

## What about frost events causing no fruit investment?
* You basically need a new state for pre-seed masting (flower masting): so now (1) non-masting, (2) flower-masting, (3) seed masting. 
* You can add this, but if you don't have new measures (within each year) it's not that help.
* Then you are basically marginalizing out the flower masting into a two-state model -- that's what we have! We just need to re-interpret our model. **Good point to add to the paper:** we need to get this data to go to a three-state model (the crop people know this). 
* We maybe should write out the full model of 3 states and see if one version of how to define each state (e.g., Lizzie defines masting as flowers at end of year 1) is better? 
* Maybe we should add frosting as affecting staying in non-masting?