# To Import Training Labs

1. Install [Intellij Community](https://www.jetbrains.com/idea/download) and open intellj application. 

2. Proceed with cloning/downloading [TrainingLabs](https://github.com/CertifaiAI/TrainingLabs) from Github.

3. Click the **open** button in Intellij,

<p align="center">
  <img width="500"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/openproject0.png">
</p>  

  
and proceed with choosing the pom.xml at the root path of TrainingLabs (TrainingLabs/pom.xml).

<p align="center">
  <img width="500"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/openproject1.png">
</p>  


4. Wait for the bar to complete to start run any programs. (The bar normally appear at bottom right corner).

<p align="center">
  <img width="300"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/openproject2.png">
</p>  



# Java Setup

## Download and select **Bellsoft Liberica JDK 8**

1. Open up Intellij, go to **File** -> **Project Structure**

<p align="center">
  <img width="500"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/project_structure.png">
</p>  


2. Go to the field of **Project SDK**, choose **Add SDK** from the drop down and proceed to download **Intellij Plugin Platform SDK**.

<p align="center">
  <img width="800"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/addSDK.png">
</p>  


3. Download **Bellsoft Liberica JDK 8**


<p align="center">
  <img width="800"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/downloadJDK.png">
</p>  

4. Click **Apply** upon complete download

<p align="center">
  <img width="800"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/applyjdk.png">
</p>  


5. Make sure that in the **project** tab, the project language level is set to **8**, click **OK** to reflect the changes

<p align="center">
  <img width="800"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/languagelevel.png">
</p>  

## Set each modules is imported and the project language level is set to **8**
Going to **File -> Project Structure**, and head to second tab **Modules**
There should be  
- dl4j-cv-labs
- dl4j-labs
- traininglabs

<p align="center">
  <img width="800"src="https://s3.eu-central-1.wasabisys.com/certifai-wiki/TrainingLabs/module.png">
</p> 


### Other things to aware
- Make sure that there is no spaces in the full paths of TrainingLabs.  
```
[NO!] 
C:\Users\john doe\Documents\TrainingLabs

[OK!] 
C:\Users\johndoe\Documents\TrainingLabs
C:\Users\john_doe\Documents\TrainingLabs
C:\Users\john-doe\Documents\TrainingLabs
```