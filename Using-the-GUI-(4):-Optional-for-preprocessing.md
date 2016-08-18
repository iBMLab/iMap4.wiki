### Optional  
Optional features include the aforementioned **Rescale**, **Mask** generation and spatial **Normalization** on the fixation map.  

***

**Rescale**: Linear downsampling using imresize in Matlab with "nearest" method.  
<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/fig%20(25).PNG" alt="iMap4 GUI21" />  

***

**Mask**: In *i*Map4, model fitting is only performed within a given mask, as the sparse outliners in 2D fixation map are very likely to generate erroneous estimation. The default threshold is the full width at half maximum (FWHM) for the minimal fixation duration after smoothing.
<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/fig%20(26).PNG" alt="iMap4 GUI22" />  

***

**Normalization** (not shown here) could be done either by performing pixel-wise Z-score or divide by total trial/condition duration. 