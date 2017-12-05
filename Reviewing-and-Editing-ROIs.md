## Reviewing and cleaning up neurons

After completion of CaImAn algorithms, the toolbox will automatically save a file with the processed data (*_processed.npz).
<br>
<br>
![](https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/roi_review1.png)
<br>
<br>
<br>
Use the Review->Review ROIs option (after loading a processed file) to review the output of the CNMF algorithms.
<br>
<br>
![](https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/roi_review2.png)
<br>
<br>
<br>
### Editing Neurons

The interface allows you for multiple operations on single neuron ROIs including: 
<img align="right" width="80" height="200" src="https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/roi_review3.png">

- selection of two neurons (active-blue, and previous-red) for trace comparison 
- scrolling through neurons sequentially (using next/previous neuron)
- deleting individual neurons (delete button)

In cases where a neuron ROI is accidentally deleted, or missed by the algorithms, an "add-neuron" option allows for the manual addition of an ROI (note: currently only a circular ROI can be added).
<br>
<br>
<br>
### Movie Scrolling

The imaging movies are scrolable via the frame bar at the bottom of the screen and there are multiple color schemes available (viridis, grey, plasma) for viewing.
<br>
<br>
<br>
### Saving Progress and Exporting Results <img align="right" width="80" height="200" src="https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/roi_review4.png">

It is possible to save progress during the reviewing process and reload the progress at a later time (even after closing the toolbox). Once the editing process is complete, the Export-Data button will save a file for later editing and processing (see Reviewing Spikes).

