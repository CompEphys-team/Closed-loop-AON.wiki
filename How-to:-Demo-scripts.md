### Instructions for installing demo scripts

**AcquisitionDemo.bsh**

First install [MicroManager](https://micro-manager.org/wiki/Version_2.0) (MM) for your OS. When finished, open MM and select Demo configuration to start with. This will result in opening of GUI which is connected to so-called demo camera. Download AcquisitionDemo.bsh as well. In MM go to _Tools > Script Panel > Open_ and open the script. Click on _Add_ to make it permanently stay in your sidebar (area on the left side).

Pictures captured with demo camera are sine wave gratings with different spatial frequencies, therefore, analysis algorithm from AnalysisDemo.py will not be successful in finding neurons and process their activity since there are no any. To circumvent this problem and for script testing purposes, I have provided calcium recording movie which is going to be used instead, i.e. to mimic results obtained from imaging with actual camera. Note that AcquisitionDemo.bsh still captures frames using demo camera and saves results, just as it would if MM was connected to the real camera, however, this file is not used by AnalysisDemo.py.

**AnalysisDemo.py**

First install [CaImAn](https://caiman.readthedocs.io/en/master/Installation.html) toolbox as instructed. Download AnalysisDemo.py as well (and preferably open the script with Spyder; call Spyder from your caiman conda environment). 

Image analysis is done by OnACID, online algorithm for processing streaming frames during calcium/fluorescence imaging. One should have some previous knowledge about the population being imaged in order to set the right analysis parameters. Here, I have provided parameter values suitable for demo movie processing. CaImAn/python and MM communicate via named pipes by sending each other cue-messages which trigger crucial processing steps in both software. One can follow their correspondence (and which steps are being executed) in python and MM console/prompt windows when the pipeline is running.


### How-to: Running the Acquisition and Analysis pipeline

MicroManager and CaImAn/python communicate via channels which fist have to be opened. This was set to be done from python environment, therefore, **first** start AnalysisDemo.py script and **only then** start the AcquisitionDemo.bsh protocol. There are multiple crucial steps in full pipeline execution:

1. 

