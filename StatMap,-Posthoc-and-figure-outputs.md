### StatMap

A Matlab structure outputed from **imapLMMcontrast** or **imapLMMmcc**. It contains the following fields:  

{opt}  
   Matlab structure, carries information about the statistical values  
  * opt.type     - model/fixed/random/model beta/predictor beta  
  * opt.alpha    - default 0.05  
  * opt.c        - for coefficients and Catepredictors only, cell array containing contrast vector/matrix  
  * opt.h        - for coefficients and Catepredictors only, cell array containing hypothesis vector/matrix  
  * opt.onetail  - option to do onetail test, perform on two tail threshold for convenience (alpha/2)  
  * opt.name     - for coefficients and Catepredictors only, name of each contrast (for plotting)  
 
{Pmap}  
   P-value map of the preformed linear contrast, not applied when opt.type=model.

{Pmask}  
   Statistical significant map of the preformed linear contrast, not applied when opt.type=model.

{F/Tmap}  
   Statistical value map of the preformed linear contrast, not applied when opt.type=model.

{betamap(optional)}  
   Beta value map of the preformed linear contrast, only applied when the linear contrast is a vector (i.e., _Rank_=1)

{labels of the maps}  
   Names of different linear contrasts.


### Posthoc


### Figure outputs
