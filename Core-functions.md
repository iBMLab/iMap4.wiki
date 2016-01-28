### Model fitting  

  * **imapLMM** - Core function of *i*Map4. It called Matlab class _LinearMixedModel_ from Statistics Toolbox™ (R2013b or above) to estimate the LMM function.  

      Usage: [LMMmap,lmexample] = **imapLMM**(FixMap,PredictorM,Mask,opt,formula,varargin)  
      Input: 
    * FixMap - total number of trials × xSize × ySize  
    * PredictorM - dataset format of condition Matrix, total number of trials × number of predictor. Categorical column must set to nominal  
    * Mask - 2D mask, for reducing the number of computation  
    * opt - structure. option to define parallel grid (opt.parallelname) and option to compute each single categorical condition beta (opt.singlepredi)  
    * formula/varargin - same as fitlme, type '>>help fitlme' for more information    

  * **imapGLMM** - same usage as **imapLMM**, but instead of fitting a Linear Mixed Model it fits a Generalized Linear Mixed Model. It gives you the possibility to fit other distribution in the exponential family. However, you cannot perform spatial clustering on the output yet - we are still developing appropriate method for the statistical testing of spatial GLMM model.


### Statistics and Hypothesis testing

  * **imapLMMcontrast** - It takes [LMMmap](https://github.com/iBMLab/iMap4/wiki/LMMmap) and outputs the conventional model fitting parameters and model statistics. 