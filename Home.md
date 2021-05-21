# News

* We are currently preparing an initial release of GLMsingle, including example scripts and tutorials. Stay tuned.

# Basic information

GLMsingle is introduced and described in the following pre-print:
  [Allen, E.J., St-Yves, G., Wu, Y., Breedlove, J.L., Dowdle, L.T., Caron, B., Pestilli, F., Charest, I., Hutchinson, J.B., Naselaris, T.\*, Kay, K.\* A massive 7T fMRI dataset to bridge cognitive and computational neuroscience. bioRxiv (2021)](https://doi.org/10.1101/2021.02.22.432340)

GLMsingle is an analysis technique (an algorithm) for obtaining accurate estimates of single-trial beta weights in fMRI data. 

If you have questions or discussion points, please use the Discussions feature of this github repository.

# FAQ

* What are the main things that GLMsingle does?

  * Primarily, the main components of GLMsingle include (1) a "library of HRFs" technique where an empirically derived set of HRF timecourses are used as potential HRFs for each voxel in your dataset, (2) the GLMdenoise technique where data-driven nuisance regressors are obtained and added into the GLM (based on cross-validation for determining how many nuisance regressors to add), and (3) ridge regression as a way to improve robustness of single-trial beta estimates. The technique relies on heavy amounts of computation, but is implemented in a relatively efficient manner, and could therefore serve as a go-to tool for deriving beta estimates from many types of fMRI experimental data.

* In GLMsingle, the GLMdenoise and ridge regression (RR) components of the method require experimental conditions to repeat across runs. How should I think about whether this is appropriate for my experiment?

  * In order to determine the hyperparameter settings, it is indeed necessary for some amount of repeated trials to exist in the data given to GLMsingle. It is true that, in a sense, any component of the fMRI data that does not repeat for the repeated trials associated with a condition is thought of a "noise" by the cross-validation process. Hence, there is some potential risk that components of interest might be removed. However, for the most part, we believe that the risk of this is actually minimal. This can be seen by thinking about the nature of the effects of GLMdenoise and RR. GLMdenoise is simply trying to capture variance that appears to be spatially/globally correlated across voxels in the dataset; hence, its flexibility is actually quite limited. RR can only dampen the instabilities of beta estimates that persists across temporally nearby trials and in a uniform manner for all trials in the experiment; hence, its flexibility is also quite limited.

* What are the metrics of quality that are relevant here?

  * The philosophy behind GLMsingle lies primarily in cross-validation. Internal to the algorithm is the use of cross-validation to determine the two main "hyperparameters" that are used --- one is the number of nuisance regressors (which are derived via PCA on a noise pool of voxels) to add into the GLM model, and the other is the amount of ridge regularization to be applied to each voxel. The idea is that the hyperparameters that best generalize to the unregularized single-trial betas in some left-out data are the appropriate parameters to use.

    More generally, the quality metric is essentially "reliability" or "reproducibility". Typically, in an experiment you have experimental conditions that are presented multiple times. The assumption is that the signal induced by a given condition should reproduce across different trials.

    The concept of noise ceiling is essentially a sophisticated method to quantify reliability. A simpler metric that can assess reliability is simply taking the responses obtained for a voxel and checking its reliability across different trials. For example, you could split the data into two halves and correlate the signal estimated on one half with the signal estimated on the other half.

* I noticed that GLMsingle needs some conditions to repeat across runs. But my experiment is not fully balanced in this regard. Is this a problem?

  * In general, we don't think that balancing is that critical (though of course it is hard to say something general in a definitive way). The reason lies in thinking about the nature of the technique --- the repeats are simply used to set the hyperparameters (number of nuisance regressors; fractional regularization amount for each voxel), and it is difficult to see how these hyperparameters might be unduly biased by unbalanced experimental conditions. Intuitively, one can think about it in this way: GLMsingle has no access to your scientific hypotheses, so how could it somehow corrupt your data in that sort of manner? That being said, with extremely imbalanced designs, one should take some time to think things through.

* How does R^2 start becoming meaningful in the full FITHRF_GLMDENOISE_RR version?

  * For a single-trial design matrix, essentially the predictors are too flexible and are happy to capture essentially all or almost all of the variance in the time-series data from a voxel, even if that voxel contains no actual signal. Thus, for ASSUMEHRF or FITHRF or FITHRF_GLMDENOISE type models, the R^2 values from these models are more or less meaningless (everything looks "good"). However, the RR technique, as a direct consequence of the fact that it will shrink betas to 0 in accordance to the cross-validated generalizability of the single-trial beta estimates, will essentially leave unperturbed the good voxels with lots of SNR and aggressively shrink the bad voxels with little or no SNR. As a consequence, the variance explained by the beta estimates that are produced by RR will be directly related to the "goodness" of the voxel as determined by the cross-validation procedure. Thus, RR results will have high R^2 values for the voxels that seem to have reproducible beta estimates across runs.

* Why does ridge regression improve beta estimates?

  * Ridge regression imposes a shrinkage prior on regression weights, with the exact amount of regularization controlled by the hyperparameter. In regression problems where there are correlations across the predictors, ordinary least-squares estimates of regression weights are unbiased but can suffer from high variance (i.e. affected by noise). By imposing some amount of shrinkage, the ability of the estimated regression weights to be more generalizable to unseen data can be improved.

* What is the interpretation of the scale and offset?

  * By default, after the application of RR, GLMsingle applies a post-hoc scale and offset to the single-trial betas obtained for a given voxel to best match what is obtained in the unregularized case. The reason for this is that due to shrinkage, the betas for a voxel are generally "shrunken" down close to 0, and therefore have some bias to be small. The theory is that presumably, there is likely sufficient data to at least estimate the first moment (mean) and second moment (std dev) of the beta weights in the case of unregularized estimation. So, it seems relatively benign to apply a simple scale and offset to the beta weights to component for the shrinkage bias. For many post hoc uses of the beta estimates, a scale and offset is likely to be not of concern; but certainly one think hard about whether or not this is the case for any given analysis of interest.

* In the NSD data paper, in the calculation of the noise ceiling, the beta weights are z-scored. What's going on there?

  * The NSD experiment involves aggregating responses across many distinct scan sessions. Z-scoring is proposed as a potential (simple) method to reduce instabilities that exist across different scan sessions. Obviously, z-scoring can throw away relevant information, so one should be careful in that regard. Note that in general, in calculating a noise ceiling, it is not necessary to z-score; however, the specific details of the noise ceiling calculation will differ.

# Things to watch out for

* If you use the input option to use a canonical HRF (instead of the library of HRFs), the filename that is written is still "FITHRF" (even though the results reflect what the user specified).