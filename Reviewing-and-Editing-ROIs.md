## Reviewing and cleaning up neurons

After completion of CaImAn algorithms, the toolbox will automatically save a file with the processed data (*_processed.npz).

![](https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/roi_review1.png)

Use the Review->Review ROIs option (after loading a processed file) to review the output of the CNMF algorithms.

![](https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/roi_review2.png)

### Editing Neurons

The interface allows you for multiple operations on single neuron ROIs including: 
<img align="right" width="80" height="200" src="https://github.com/catubc/caiman_toolbox/blob/master/documentation/pics/roi_review3.png">

- selection of two neurons (active-blue, and previous-red) for trace comparison 
- scrolling through neurons sequentially (using next/previous neuron)
- deleting individual neurons (delete button)

In cases where a neuron ROI is accidentally deleted, or missed by the algorithms, an "add-neuron" option allows for the manual addition of an ROI (note: currently only a circular ROI can be added).

### Saving Progress and Exporting Results