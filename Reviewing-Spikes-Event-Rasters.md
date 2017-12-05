## Reviewing Spikes/Event Rasters

The final step in data processing involves extracting events/spikes/bursts from the calcium activity data. This is achieved using CaImAn deconvolution algorithms (e.g. foopsi).
<br>
<br>
![](https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/spike_review1.png)
<br>
<br>
<br>
Once a ROI file has been exported (see Reviewing ROIs page), it can be loaded using the Review->Review-Spikes menu. An event-detection threshold can be set and the deconvolution algorithms can be run. 

Once complete the toolbox will save a .mat file containing (for each neuron) the original calcium traces, deconvolved traces, foopsi spiking/event probability metrics and binarized raster for the specific foopsi threshold chosen. The .mat files will be saved in same location as the original data. 
<br>
<br>
The rasters for all detected neurons can be viewed using the View-all-rasters button.
<br>
<br>
![](https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/spike_review2.png)
<br>
<br>
<br>
For each neuron it is possible to review calcium activity traces (blue), deconvolved traces (orange), foopsi spiking probability curves (green) and binarized rasters (black vertical lines) using the View-neuron button.

![](https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/spike_review3.png)