### Parameters
You need to specify the following parameters:   

Screen resolution in your experiment (x and y), in the current example is 1280×1024.  

The resolution of the presented stimuli during experiment (in pixel), here is also 1280×1024.  

Screen size in centimeters, in this case 37×30 cm.  

Participant distance to the screen (83 cm).  

<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2816%29.PNG" alt="iMap4 GUI12" />  
The parameters are mandatory to be filled before proceeding.  

*Please note: the fixation X and Y from your input file should be a relative fixation location in reference with the stimuli. See below as an example.*  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2817%29.PNG" alt="iMap4 GUI13" />  

***
### Predictors  
First specify the columns that refer to Subject, Trial, fixation X, Y and Duration.  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2818%29.PNG" alt="iMap4 GUI14" />  

*i*Map4 will then ask for the predictors you would like to include in the modeling (your experiment conditions – fixed effects, and random covariance you would like to control – random effects). The selected variables will be saved in PredictorM.mat as one of the output files.  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2819%29.PNG" alt="iMap4 GUI15" />  
*Please note: verify carefully whether you would like to treat your predictors as continuous (e.g., subjective rating) or categorical (e.g., gender). By default, the type of predictor is set to categorical if it has less than 5 levels.*  

A pop-up window will appear for you to specify the fixation map type (the value on the map represents either fixation durations or fixation numbers). Moreover, you could include or exclude specific fixation (e.g., exclude the first fixation).  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2820%29.PNG" alt="iMap4 GUI16" />  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2821%29.PNG" alt="iMap4 GUI17" />  
Now you can proceed to the next step in the GUI: [Smoothing Methods](https://github.com/iBMLab/iMap4/wiki/Using-the-GUI-(3):-Create-smoothed-fixation-matrix)