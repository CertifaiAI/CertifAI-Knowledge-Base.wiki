## Step-by-Step Solutions

To have better understanding of what is cuDNN and what it is used for, please refer the video below:

[![Watch the video](https://img.youtube.com/vi/ec-fRk0ou4U/sddefault.jpg)](https://youtu.be/ec-fRk0ou4U)

In short, we will need to install CUDA and cuDNN first in our machine to be able use cuDNN library in our project. Note that we can only use CUDA and cuDNN if our machine have [CUDA-enabled GPUs](https://developer.nvidia.com/cuda-gpus). To make thing easier, follow these few steps:
1. Install CUDA and cuDNN of following version:
   - <a href="https://developer.nvidia.com/cuda-10.1-download-archive-update2">CUDA version v10.1.243</a>
   - `cuDNN v7.6.3 (August 23, 2019), for CUDA 10.1` which can be downloaded <a href="https://developer.nvidia.com/rdp/cudnn-archive">here</a> as follows:
   <img src="https://github.com/muhammad-amirul-96/images/blob/main/cudnn-ver.png?raw=true" width="800"/>

2. Uncomment the lines in the two POM.xml files.
   - `TrainingLabs>dl4j-cv-labs>pom.xml`
   <img src="https://github.com/muhammad-amirul-96/images/blob/main/pomm.png?raw=true" width="800"/>

   - `TrainingLabs>dl4j-labs>pom.xml`
   <img src="https://github.com/muhammad-amirul-96/images/blob/main/pomm2.png?raw=true" width="800"/>
3. Edit POM.xml file in `TrainingLabs>pom.xml`
   <img src="https://github.com/muhammad-amirul-96/images/blob/main/pom3.png?raw=true"/>
4. Reload maven 

If you need further explanation, please find the link for installation guide below:
1. CUDA installation guide: https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html
2. cuDNN installation guide: https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html

### Key Takeaway
If our machine has CUDA-enabled GPUs installed, we can make use of the GPUs to accelerate our application. However, to be able to utilize the GPUs for our project, please make sure that CUDA and cuDNN is installed, and the Java Maven dependencies is add properly.
