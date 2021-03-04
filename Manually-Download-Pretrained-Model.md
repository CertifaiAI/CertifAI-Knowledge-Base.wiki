## When will this solution may be helpful?:

SSLException Error happens when there is a lost of connection between server and client. There is no way to resume a download in Intellij. Rerunning the whole file is still an option as a second attempt to try downloading the model again, but a much safer way would be to direct download the pretrained model using a browser.

## Step-by-step Solution:

1. Click on any of the following links listed at the bottom to start downloading the pretrained model that you require into your local machine.

2. Once download completes, navigate to the 'models' folder based on your respective OS.

* **Ubuntu**:
  `/home/{user}/.deeplearning4j/models`
* **Windows**:
  `C:/Users/{user}/.deeplearning4j/models`

![image](https://user-images.githubusercontent.com/76937732/109835104-ddddf800-7c7d-11eb-9b36-a8622caa1fdc.png)


3. Here, you should have a parent folder coherent to the model that you are downloading. Create one if you don't have it. Your parent folder should _FOLLOW THE EXACT NAMING CONVENTION AS IN HERE!_ Eg: If you are using one of the models from the 'VGG16' family, you will need a folder named 'vgg16'.

![image](https://user-images.githubusercontent.com/76937732/109836435-1c27e700-7c7f-11eb-82d9-ce8c06c104c6.png)

4. Open the relevant parent folder and paste your recently downloaded model here. 

5. If after pasting, you have two .zip files that the only difference is the '...-Copy' suffix, retain the one with the suffix and delete the other. After deleting, remove the '-Copy' suffix by modifying the current name of the file.

![image](https://user-images.githubusercontent.com/76937732/109838791-71fd8e80-7c81-11eb-9365-5ff7543440b6.png)

### Links to all pretrained models

**VGG16**

* https://dl4jdata.blob.core.windows.net/models/vgg16_dl4j_inference.zip
* https://dl4jdata.blob.core.windows.net/models/vgg16_dl4j_cifar10_inference.v1.zip
* https://dl4jdata.blob.core.windows.net/models/vgg16_dl4j_vggface_inference.v1.zip

**VGG19**

* https://dl4jdata.blob.core.windows.net/models/vgg19_dl4j_inference.zip

**TINY YOLO**

* https://dl4jdata.blob.core.windows.net/models/tiny-yolo-voc_dl4j_inference.v2.zip

**UNET**

* https://dl4jdata.blob.core.windows.net/models/unet_dl4j_segment_inference.v1.zip

**YOLO2**

* https://dl4jdata.blob.core.windows.net/models/yolo2_dl4j_inference.v3.zip