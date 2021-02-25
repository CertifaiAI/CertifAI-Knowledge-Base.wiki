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
![](https://github.com/muhammad-amirul-96/images/blob/main/idea.png?raw=true)

2. `TrainingLabs > .iml`<br/>
![](https://github.com/muhammad-amirul-96/images/blob/main/iml.png?raw=true)

Once the file and the directory are deleted, re-import the project into intellij.

### Key Takeaway

When you import a maven project, intellij will create an intellij project (inside the .idea folder and .iml file) that mirrors the content of the pom.xml.  
If you change the pom.xml, you'll need to reload the intellij project.  **(Solution 1 - Step 1)**.   
However occasionally the changes were not reflected in the .idea folder and .iml file,  
leading to our suggestion for **Solution 2**.   


