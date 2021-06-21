# ClassifAI v2 alpha is released!
[ClassifAI v2.0.0 alpha1](https://github.com/CertifaiAI/classifai/releases/tag/v2.0.0-alpha1) is released with many new features enabled!

# Migrating V1 Data to V2
Now, each project in v2.0.0 alpha1 only contains images in a single folder. This will cause the existing projects with multiple folders import invalid in v2.

Therefore, we have built a data migration script that will assist you when you are converting your v1 ClassifAI data to v2.


There are 2 scenario users might face:
1. Project that only consists of images from only a single folder.

2. Project that consists of images from multiple folders.

## Project with Images from Single Folder
The data migration will be automatically done for you automatically.

## Project with Images from Multiple Folders
**1. Projects those are detected with multiple folders import will be prompted in a window named `Project Path Reconfiguring`.**
![image](https://user-images.githubusercontent.com/76682536/122700601-2f86ae80-d27e-11eb-911a-ea7d16e3f6e2.png)

Component details:
1. Project Type : Project is BOUNDINGBOX / SEGMENTATION.
2. Project Name : The name of project.
3. Migrate Button : Migrate Button, click to select new project path.
4. Migration Status : Status shows project migration status.

**2. Initially the project status will be not migrated.**

![image](https://user-images.githubusercontent.com/76682536/122701338-98baf180-d27f-11eb-8614-0987c7638a4c.png)

**3. To migrate a project, click the `migrate` button to select the new project path, and we will copy the images into the selected path.**

![image](https://user-images.githubusercontent.com/76682536/122705686-d2442a80-d288-11eb-9c42-01f3d31f9cc6.png)

**4. If a new project path is selected, it will be reflected in the `Project Path Reconfiguring` window**
![image](https://user-images.githubusercontent.com/76682536/122705735-e9831800-d288-11eb-9232-e58183627d69.png)

**5. Click `OK` and the migration will be done!**

![image](https://user-images.githubusercontent.com/76682536/122705945-48489180-d289-11eb-829d-f0ac6dd6e269.png)

**Outcome**

1. You will see ClassifAI Launcher shows up.

![image](https://user-images.githubusercontent.com/76682536/122706011-76c66c80-d289-11eb-91e9-57ed870ceec1.png)

2. All images in projects will be copied to the selected paths.

![image](https://user-images.githubusercontent.com/76682536/122706093-b8efae00-d289-11eb-9364-9149c539dfde.png)


### To skip certain project for migration, leave the path empty and the project will be skipped.

### Revert back to V1
1. If you decided to hold back from migrating to v2, click `cancel` button to stop the process.

![image](https://user-images.githubusercontent.com/76682536/122706431-82fef980-d28a-11eb-8f2b-586cae69be1f.png)

2. You will see a message prompted as below.
![image](https://user-images.githubusercontent.com/76682536/122706660-fdc81480-d28a-11eb-8c5f-26eae0377e42.png)

3. Uninstall ClassifAI v2 and reinstall back ClassifAI v1. 

### Support
For more support, contact hello@classifai.ai. Thank you.


