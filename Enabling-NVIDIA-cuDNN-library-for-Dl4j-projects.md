## Step-by-Step Solutions

To have better understanding of what is cuDNN and what it is used for, please refer the video below:
[![Watch the video](https://img.youtube.com/vi/ec-fRk0ou4U/sddefault.jpg)](https://youtu.be/ec-fRk0ou4U)

In short, we will need to install CUDA and cuDNN first in our machine to be able use cuDNN library in our project. Note that we can only use CUDA and cuDNN if our machine have [CUDA-enabled GPUs](https://developer.nvidia.com/cuda-gpus). Please find the link for installation guide below:
1. CUDA installation guide: https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html
2. CUDA download page: https://developer.nvidia.com/cuda-toolkit-archive
2. cuDNN installation guide: https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html
3. cuDNN download page: https://developer.nvidia.com/rdp/cudnn-archive

To make thing easier, follow these few steps:
1. Uninstall CUDA and cudnn
2. Reinstalling them but with different version release (still 10.1)
   - for CUDA, the version is CUDA 10.1.105_418.96_win10
   - for cudnn, the version is cudnn-10.1-windows10-x64-v7.6.0.64
3. Uncomment the lines in the two POM.xml files.
4. Reload maven 

Key Takeaway
If our machine has CUDA-enabled GPUs installed, we can make use of the GPUs to accelerate our application. However, to be able to utilize the GPUs for our project, please make sure that CUDA and cuDNN is installed, and the Java Maven dependencies is add properly.
