### Smoothing  
This step produces a 3D smoothed fixation map (size number_of_item × xSize × ySize). Raw fixation map is smoothed by convolve with a Gaussian Kernel in two ways in *i*Map4: 

1. The estimated method - the first dimension coded for each condition in each participant; 
2. Single-trial method - the first dimension coded for each single trial.  

A pop-up will first appear for you to decide the smoothing parameter. *i*Map4 uses a Gaussian Kernel with the full width at half maximum (FWHM) set to 1° visual angle. iMap 4 will automatically convert the visual angle into pixel value, notice that here in this example we will set it to 20 pixel.  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2822%29.PNG" alt="iMap4 GUI18" />  
You can click **Generate** on the left to visualize another subject/Trial, or you can change the parameter and click **Validate** to see the smoothing effect. The smoothing will begin when you click on **Done**. Finally, a pop-up will show you the directory where the resulting matrixes have been saved.  

<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2823%29.PNG" alt="iMap4 GUI19" />  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2824%29.PNG" alt="iMap4 GUI20" />  


Alternatively, you can select the Single-trial method. It is the most appropriate if you have a continuous predictor variating at single-trial level. You will need to perform rescaling first to reduce memory usage and computational time. A pop-up will lead you to perform rescaling. (It’s the same one when you click on **Rescale** in Optional). After that, the procedure will be identical to the estimated method.  
<img src="https://googledrive.com/host/0B4hqny0xipjackNISldHTEprSms/figs/fig%20%2825%29.PNG" alt="iMap4 GUI21" />  
There are a few [optional](https://github.com/iBMLab/iMap4/wiki/Using-the-GUI-(4):-Optional-for-preprocessing) preprocessing steps you could apply. Alternatively, you can proceed to [visualized the data](https://github.com/iBMLab/iMap4/wiki/Using-the-GUI-(5):-Descriptive-Statistics-Report) and perform [modeling using Linear Mixed Model](https://github.com/iBMLab/iMap4/wiki/Using-the-GUI-(6):-Spatial-Mapping-Using-Linear-Mixed-Models)