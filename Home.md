# News

* We are currently preparing an initial release of GLMsingle, including example scripts and tutorials. Stay tuned.

# Basic information

GLMsingle is introduced and described in the following pre-print:
  [Allen, E.J., St-Yves, G., Wu, Y., Breedlove, J.L., Dowdle, L.T., Caron, B., Pestilli, F., Charest, I., Hutchinson, J.B., Naselaris, T.\*, Kay, K.\* A massive 7T fMRI dataset to bridge cognitive and computational neuroscience. bioRxiv (2021)](https://doi.org/10.1101/2021.02.22.432340)

GLMsingle is an analysis technique (algorithm) for obtaining accurate estimates of single-trial beta weights in fMRI data. 

If you have questions or discussion, please use the Discussions feature of this github repository.

# FAQ

* Noise ceiling as a metric of data quality
* Why is z-scoring each voxel’s responses necessary in order to compute NCSNR
* How much does the interpretability of NCSNR change when you have 3 vs. 4 vs. 5 vs. even more repeats? 
* Why does ridge regression in particular improve beta estimates, over and above other regularization techniques?
* What are the assumptions/implications of b3 vs. b2?  cross-validation (replicability fo the response across separate trials of an image). // the actual effects induced by GLMdenoise and/or RR, the likelihood that those techniques would actually "remove" things you are interested in is very low.   GLMdenoise only does weird noise effects present in noise voxels.  RR only dampens consecutive-trial-to-trial instabilities. ...
* What statistical factors influence the choice of frac alpha for a given voxel
* xvalscheme, when should i use?
* what is the interpretation of the scale and offset?
* What about condition imbalances across runs ?
* How does R2 start becoming meaningful in b3??

  * the reason that there is a separation between good voxels and crap voxels is due to the ridge regularization --->  with no shrinkage, the single trial GLM is so flexible that it can essentially fit all the variance. By shrinkage, we actually hurt the ability of the GLM to explain variance. this is desired.

# Things to watch out for

* filenames are the same..