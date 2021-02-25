## Step-by-Step Solutions

To have better understanding of what is cuDNN and what it is used for, please refer the video below:

[![Watch the video](https://img.youtube.com/vi/ec-fRk0ou4U/sddefault.jpg)](https://youtu.be/ec-fRk0ou4U)

In short, we will need to install CUDA and cuDNN first in our machine to be able use cuDNN library in our project. Note that we can only use CUDA and cuDNN if our machine have [CUDA-enabled GPUs](https://developer.nvidia.com/cuda-gpus). To make thing easier, follow these few steps:
1. Install CUDA and cuDNN of following version:
   - <a href="https://developer.nvidia.com/cuda-10.1-download-archive-update2">CUDA version v10.1.243</a>
   - `cuDNN v7.6.3 (August 23, 2019), for CUDA 10.1` which can be downloaded <a href="https://developer.nvidia.com/rdp/cudnn-archive">here</a> as follows:

  <img src="https://user-images.githubusercontent.com/77421349/109098996-46e4dd80-775d-11eb-9e59-e77fa50fd6d6.png" width="800"/>

<br/>
<br/>

2. Uncomment the lines in the two POM.xml files.
<ul>
<li>
<code>TrainingLabs>dl4j-cv-labs>pom.xml</code>
<br/>
<br/>
<img src="https://user-images.githubusercontent.com/77421349/109098982-42b8c000-775d-11eb-8a3e-ceb103ed2b4f.png" width="800"/>
</li>
<br/>
<li>
<code>TrainingLabs>dl4j-labs>pom.xml</code>
<br/>
<br/>
<img src="https://user-images.githubusercontent.com/77421349/109098984-43515680-775d-11eb-9512-1021d7024b2f.png" width="800"/>
<br/>
</li>
</ul>

3. Edit POM.xml file in `TrainingLabs>pom.xml`

   <img src="https://user-images.githubusercontent.com/77421349/109098981-42202980-775d-11eb-89e6-30348d1be3d0.png"/>
4. Reload maven 

If you need further explanation, please find the link for installation guide below:
1. CUDA installation guide: https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html
2. cuDNN installation guide: https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html

### Key Takeaway
If our machine has CUDA-enabled GPUs installed, we can make use of the GPUs to accelerate our application. However, to be able to utilize the GPUs for our project, please make sure that CUDA and cuDNN is installed, and the Java Maven dependencies is add properly.
