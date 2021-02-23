## Step-by-step Solutions:
1. Delete the downloaded/corrupted pretrained model file named **yolo2_dl4j_inference.v3.zip**. We can know the file is corrupted when the checksum of the file is not the same as the expected checksum which can be seen at the log. Please refer image below:

![](https://github.com/muhammad-amirul-96/images/blob/main/ng.png?raw=true)

   The file that need to be deleted can be found in the following paths:
* Ubuntu:
  `/home/{user}/.deeplearning4j/models/yolo2/yolo2_dl4j_inference.v3.zip`
![](https://github.com/muhammad-amirul-96/images/blob/main/folder_location_ubuntu.png?raw=true)
* Windows:
  `C:/Users/{user}/.deeplearning4j/models/yolo2/yolo2_dl4j_inference.v3.zip`
![](https://github.com/muhammad-amirul-96/images/blob/main/windows.png?raw=true)  
2. Run ImageObjectDetection in Intellij. It may take a while to run the code, since the pretrained model file will be downloaded during the process. So, please be patient and **do not stop** the program while it is still running, or else the pretrained model file will be corrupted again. The checksum of the file will be the same as the expected checksum. Please refer image below:

![](https://github.com/muhammad-amirul-96/images/blob/main/okay.png?raw=true)

(Alternative Step 2).
Directly copy the url of interest in the browser to download the file. The configuration file is in [here](https://github.com/CertifaiAI/TrainingLabs/blob/be3c7b0b462fe528bedef2eb7631dbde3a3b3678/dl4j-cv-labs/src/main/resources/config.properties).  
Proceed with putting it on the path where the model should be placed.


