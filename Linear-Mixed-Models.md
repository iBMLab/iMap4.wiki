### Linear Mixed Model - a brief demo:

In a GLM setting, 

> _y_ = **X**_β_ + _ε_   

only _ε_ is the random effect:

<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/regression1.png" alt="regression1" />  

_ε_ is normally distributed and has a mean of zero. If you applied regression with such assumption, then it doesn't matter your data is actually from multiple subjects:

<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/regression2.png" alt="regression2" />  

_The data are the same as above, with each subject outlined in different color_

In real life research, things usually get messy, for example:

<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/random_Intercept_and_model.png" alt="example2-orig" />  

or  

<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/random_Intercept_and_slope_model.png" alt="example2-orig" />  

And these situations can be handle perfectly in a Linear Mixed Model, which expressed these effect as random:

> _y_ = **X**_β_ + **Z**_b_ + _ε_   

In <img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/random_Intercept_and_model.png" alt="example2-orig"  width="200" height="200"/>, we can expressed the subject intercept as the random effect, which gives us a random intercept model.

In <img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/random_Intercept_and_slope_model.png" alt="example2-orig"  width="200" height="200"/>, we just add the fixed predictor as a separate column into the **Z** from above, returning a random intercept and slope model.

And the same could be applied with categorical predictor, for example, a random slope model below (with no random intercept):

<img src="https://dl.dropboxusercontent.com/u/80320428/iMap4_guidebook_img/random_and_slope_model_with_categorical_predictor.png" alt="example2-orig" />  

Using linear mixed model, you can take into account effect such as mixed-effect (i.e., both within- and between- subject effect) and repeated measurements. And with *i*Map4, you can now applied this powerful model on your eye tracking data as well!

Mixed models are a complex subject and many underlying details are beyond the scope of this paper. For a general thoughtful introduction to mixed models, users of the toolbox should refer to Raudenbush & Bryk (2002) and McCulloch, Searle & Neuhaus (2011). 

***

### Linear Mixed model in Matlab

*i*Map4 calls [_LinearMixedModel_](http://uk.mathworks.com/help/stats/linearmixedmodel-class.html) from Matlab for model estimations. You can find the relate concepts in Matlab help file:  

[Linear Mixed-Effects Models](http://www.mathworks.com/help/stats/linear-mixed-effects-models.html)  

This page explains the basic concept of Linear Mixed Model.

[Estimating Parameters in Linear Mixed-Effects Models](http://www.mathworks.com/help/stats/estimating-parameters-in-linear-mixed-effects-models.html)  

This page explains the methods for estimating parameters in Matlab: Maximum likelihood estimation (ML) and Restricted maximum likelihood estimation (ReML).

[Linear formula notation (Wilkinson Notation)](http://www.mathworks.com/help/stats/wilkinson-notation.html)  

This page explains how to express your linear formula.

