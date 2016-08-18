### Post-hoc Analysis in Significant Cluster(s)  

Here we show how to perform a post-hoc analysis in a significant cluster.  
After performing ANOVA or linear contrast, one or more masks will be generated. You can then perform post-hoc in these masks (similar idea as the Region or Area of interested). A post-hoc analysis is applicable if any interaction presented, or any condition contains multiple levels. You can select one or more significant area(s) as data-driven ROI(s) for the post-hoc.  

If you are using the GUI, click on **Post-Hoc**.  
Then selected the correspondent [RawMap](https://github.com/iBMLab/iMap4/wiki/Input-Matrix#rawmap):  
<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/fig%20(62).PNG" alt="iMap4 GUI58" />  
*Please note: in the GUI you should perform this step right after _ANOVA_ or _Linear Contrast_.*  


or simply:  
  
      >> [PostHoc] = imapLMMposthoc(StatMap_c,RawMap,LMMmap,'mean');
  

A pop-up will appear for you to select the region. You can select multiple regions and press “Enter” when finish. You can also press “Enter” without selecting anything to skip a mask. Student t-tests of the raw fixation value for all possible pair comparison of the categorical predictors within the mask will be performed.  
<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/fig%20(63).PNG" alt="iMap4 GUI59" />  
<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/fig%20(64).PNG" alt="iMap4 GUI60" />  

Significant contrast is shown in the last matrix.