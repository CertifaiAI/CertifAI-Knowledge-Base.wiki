# Step by Step Solutions

## Solution 1

**Step 1 :** Reimport maven project (Reload project)

![](https://github.com/NazurahK0501/image/blob/main/Update%20pom%20file/reimport%20maven.png)

**Step 2 :** If it still does not works, go to File -> Invalidate cache and restart.

![](https://github.com/NazurahK0501/image/blob/main/Update%20pom%20file/invalidate%20cache.png)

Then, try **Step 1** again.

## Solution 2

If Solution 1 did not resolved the issue, delete the **.idea directory** and the **project's .iml file** as follows:
1. `TrainingLabs > .idea`<br/>
![](https://user-images.githubusercontent.com/77421349/109098976-40566600-775d-11eb-9a3f-55a17764f05c.png)

2. `TrainingLabs > .iml`<br/>
![](https://user-images.githubusercontent.com/77421349/109098978-40eefc80-775d-11eb-9292-4dabe7568063.png)

Once the file and the directory are deleted, re-import the project into intellij.
Click `File > Close Project` and re-import the pom.xml with the project as follows:

![ezgif-2-060140d7deba](https://user-images.githubusercontent.com/77421349/109122963-46ac0880-7784-11eb-84fc-6a375b6f4207.gif)

You can refer to [Intellij Proper Setup for Training Labs to Run](https://github.com/CertifaiAI/CertifAI-Knowledge-Base/wiki/Intellij-Proper-Setup-for-Training-Labs-to-Run) on how to import the project properly **(step 3 - step 4)**

### Key Takeaway

When you import a maven project, intellij will create an intellij project (inside the .idea folder and .iml file) that mirrors the content of the pom.xml.  
If you change the pom.xml, you'll need to reload the intellij project.  **(Solution 1 - Step 1)**.   
However occasionally the changes were not reflected in the .idea folder and .iml file,  
leading to our suggestion for **Solution 2**.   


