### Pixel Wise Modeling
Although the generation mechanism of eye movement data is still largely under debate, recent theories and applications suggest that a spatial model is the most appropriate to consider the statistical analysis of fixation especially its location distribution. For example, Barthelmé, Trukenbrod, Engbert, & Wichmann, (2013) recommend using the point process framework to inference how fixations are distributed in space. While we endorse this fruitful approach and its Bayesian nature, here we aim to resolve this problem from an opposite perspective. Instead of inferring from the spatial distribution of the fixation, we infer on each location in the search space (i.e., each pixel of within the eye tracker recordable range or each pixel in the visible stimuli). In other words, we try to answer the question:  

  _“How long is this pixel being fixated (or what is the probability of this pixel to be fixated) in the function of the experimental conditions?”_.  

Formally, by applying mixed models independently on each pixel, we have:  

> _**Y**(s)_ = _**Xβ**(s)_ + _**Zb**(s)_ + _**ε**(s)_  
> 
> _for s ∈ **D** of the search space_ 

The complete procedure as implemented in *i*Map4 is explained in the figure below. Eye movement data for each participant is concatenated into one input data matrix. *i*Map4 first partition the data matrix into a fixation characteristic matrix _(red box)_ and an experiment condition information matrix _(green box)_. The fixation characteristic matrix contains fixation spatial location (*x* and *y*), fixation duration, and order index of each fixation. The experiment condition matrix contains index of each subject, index of each trial/item, and different levels of each experimental condition. Fixation durations are then projected into the two-dimensional space according to their *x* and *y* coordinates at the single-trial level. *i*Map4 then smooths the fixation duration map by convoluting it with a two-dimension Gaussian Kernel function:

> _Kernel_ ~ **Ν** (0 ,σ<sup>2</sup>_Ι_) , where I is a two by two identity matrix and the full width at half maximum (FWHM) of the Kernel is _1° visual angle_ as the default setting. 

This step is essential to account for the spatial uncertainty of eye movement recording (both mechanical and physiological) and the sparseness of the fixation locations. The Gaussian kernel could also be replaced by other 2D spatial filters to best suit the research question. 

<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%281%29.png" alt="iMap4 Procedure" />  
_Illustration of the procedure in iMap4. The input data matrix is partitioned into eye movement matrix and predictor matrix. Fixation durations are projected into the two-dimensional space according to their x and y coordinates at the single trial level for each participant. The experimental information of each trial is also summarized in a predictor table. Subsequently, the sparse representation of the fixation duration map is smoothed by convoluting it with a two dimensions Gaussian Kernel function Kernel ~ **Ν** (0 ,σ<sup>2</sup>_Ι_). After estimating the fixation bias of each condition independently for all the observers (by taking the expected values across trial within the same condition), iMap4 models the 3D smoothed fixation map (item × xSize × ySize) independently for each pixel using a LMM. The result is saved as a Matlab structure in [LMMmap](https://github.com/iBMLab/iMap4/wiki/LMMmap). iMap4 offers many parametric and non-parametric methods for hypothesis testing and multiple comparison correction._

The resulting smoothed fixation map is a 3D matrix. The last two dimensions of the fixation matrix are the size of the stimuli/search space. Information of each entry in the first dimension is stored in a predictor table, which is generated from the experiment condition matrix. Each experiment condition can be coded at the single trial level in the predictor table, or as one entry by taking the average map across trials.  

In addition, *i*Map4 provides robust estimation option by applying Winsorization in order to limit extreme values in the smoothed fixation matrix. The goal here is to reduce the effect of potentially outliers. Additional options include: spatial normalization (z-scored map or probability map), spatial down-sampling (linear transformation using _imresize_ in Matlab) in space to optimize computing speed, and mask creation to exclude irrelevant pixels.  

The resulting 3D fixation matrix is then modeled in a LMM as the response variable. The results are saved as a Matlab structure ([LMMmap](https://github.com/iBMLab/iMap4/wiki/LMMmap) as in the examples below). The fields of [LMMmap](https://github.com/iBMLab/iMap4/wiki/LMMmap) are nearly identical to the output from _LinearMixedModel_ class. For each modeled pixel, *i*Map4 saves the model criterion, variances explained, error sum of squares, coefficient estimates and their covariance matrix for both fixed and random effects, and the ANOVA results on the LMM. Additional modeling specifications, as well as other model parameters including LMM formula, design matrix for fixed and random effect, and residual degrees of freedom, are also saved in LMMmap. Linear contrasts and other analyses based on variance or covariance can be performed afterward from the model fitting information. Any other computation on the _LinearMixedModel_ output can also be replicated on [LMMmap](https://github.com/iBMLab/iMap4/wiki/LMMmap).
  
  

***
### Spatial clustering
One of the crucial assumptions of pixel-wise modeling is that all pixels are independent and identically distributed. Of course, this assumption is never satisfied neither before nor after smoothing. To ensure valid inferences on activity patterns in large 2D pixel space, we applied non-parametric statistics to resolve the biases in parameter estimation and problems arising from multiple comparisons. We developed two resampling-based statistical hypothesis testing methods for the fixed effect coefficients: a universal permutation test and a universal bootstrap clustering test. 

The resampling tests on the model coefficient for fixed effects _**β**_ are operated on the fixed effect related variances. To do so, we simply removed the variance associated with the random effects from the response matrix:  

> _**Y<sub>fixed</sub>**(s)_ = _**Xβ**(s)_ + _**ε**(s)_ =  _**Y**(s)_ - _**Zb**(s)_    
>   
> _for s ∈ **D** of the search space_ 


For any permutation test, *i*Map4 performs the following algorithms on _**Y<sub>fixed</sub>**_ for each pixel:  











