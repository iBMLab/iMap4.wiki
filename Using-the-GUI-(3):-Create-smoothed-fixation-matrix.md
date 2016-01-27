### Smoothing  
This step produces a 3D smoothed fixation map (size number_of_item × xSize × ySize). Raw fixation map is smoothed by convolve with a Gaussian Kernel in two ways in *i*Map4: 
1. The estimated method - the first dimension coded for each condition in each participant; 
2. Single-trial method that the first dimension coded for each single trial.  

A pop-up will first appear for you to decide the smoothing parameter. The default in *i*Map4 is 1° of visual angle. iMap 4 will automatically convert the visual angle into pixel value, notice that here in this example we will set it to 20 pixel.
