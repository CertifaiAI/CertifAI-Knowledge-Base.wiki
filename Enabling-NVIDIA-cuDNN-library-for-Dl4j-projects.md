## Step-by-Step Solutions

To have better understanding of what is cuDNN and what it is used for, please refer the video below:
[![Watch the video](https://img.youtube.com/vi/ec-fRk0ou4U/sddefault.jpg)](https://youtu.be/ec-fRk0ou4U)

In short, we will need to install CUDA and cuDNN first in our machine to be able use cuDNN library in our project. Note that we can only use CUDA and cuDNN if our machine have [CUDA-enabled GPUs](https://developer.nvidia.com/cuda-gpus). Please find the link for installation guide below:
1. CUDA installation guide: https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html
2. cuDNN installation guide: https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html

Key Takeaway
If our machine has CUDA-enabled GPUs installed, we can make use of the GPUs to accelerate our application. However, to be able to utilize the GPUs for our project, please make sure that CUDA and cuDNN is installed, and the Java Maven dependencies is add properly.
