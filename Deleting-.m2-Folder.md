## Step-by-step solutions

### What is .m2 folder?
Maven stores all the local dependencies in the Maven local repository. In short, when running a Maven build, all the dependencies jars will be downloaded into the local repository which is usually named as `.m2`.

Even though the dependencies jars are downloaded automatically upon executing Maven build, the downloaded jars may be corrupted at times, hence giving some error when trying to run a Maven project. When the dependencies jars are corrupted, it is better to delete the whole content of `.m2` folder so that the dependencies can be downloaded again. 

### Following are the steps to delete the `.m2` folder:


1. Go to .m2 folder.
   - **Linux** : /home/{user_name}/.m2
     ![Screenshot from 2021-03-01 14-46-45](https://user-images.githubusercontent.com/77421349/109461444-1a063280-7a9d-11eb-8ef8-7614a30f8bd5.png)
   - **Windows** : C:\Users\\{user_name}\\.m2
     ![image](https://user-images.githubusercontent.com/77421349/109458365-9d248a00-7a97-11eb-987b-018d5c85cf38.png)
   - **Mac** : /Users/{user_name}/.m2

2. Delete the `repository` folder.

3. Reopen the project in Intellij as follows:
![](https://user-images.githubusercontent.com/77421349/109122963-46ac0880-7784-11eb-84fc-6a375b6f4207.gif)

You can refer to <a href="https://github.com/CertifaiAI/CertifAI-Knowledge-Base/wiki/Intellij-Proper-Setup-for-Training-Labs-to-Run">Intellij Proper Setup for Training Labs to Run</a> on how to import the project properly (step 3 - step 4).