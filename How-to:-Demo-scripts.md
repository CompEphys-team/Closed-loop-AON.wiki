### **Instructions for installing demo scripts**

**AcquisitionDemo.bsh**: Installation and description

First install [MicroManager](https://micro-manager.org/wiki/Version_2.0) (MM) for your OS. When finished, open MM and select Demo configuration to start with. This will result in opening of GUI which is connected to so-called demo camera. Download AcquisitionDemo.bsh as well. In MM go to _Tools > Script Panel > Open_ and open the script. Click on _Add_ to make it permanently stay in your sidebar (area on the left side).

Pictures captured with demo camera are sine wave gratings with different spatial frequencies, therefore, analysis algorithm from AnalysisDemo.py will not be successful in finding neurons and process their activity, since there are no any. To circumvent this problem, I have provided calcium recording movie which is going to be used instead, i.e. to mimic results obtained from imaging with actual camera. Note that AcquisitionDemo.bsh still captures frames using demo camera and saves results just as it would if MM was connected to the real camera, however, this file is not used by AnalysisDemo.py for 

**AnalysisDemo.py**: Installation and description


### **How-to: Running the Acquisition and Analysis pipeline**


