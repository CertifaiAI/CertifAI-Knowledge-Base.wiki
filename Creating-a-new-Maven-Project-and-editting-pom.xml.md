### Step-by-step Solutions:

In this section, we will learn how to create a new Maven project from scratch. So, get your Intellij ready, and we will start it right away!

Things covered in this section:
- <a href="#mp">Creating a new Maven project</a>
- <a href="#pom">Editing the POM.xml file</a>
   - <a href="#cies">Adding `<dependecies>` tag</a>
   - <a href="#cy">Adding `<dependecy>` tag</a>
   - <a href="#artifact">Adding the artifact ID, group ID and the version of the dependency</a>
   - <a href="#maven">Load Maven changes</a>

<h3 id="mp">Creating a new Maven project</h3>

1. **To start a new Maven project, simply click `New Project>Maven` and choose `liberica-1.8` for the project SDK. Then put any name of your project as follows:**

   ![maven](https://user-images.githubusercontent.com/77421349/109761905-3afc8e00-7c2b-11eb-905b-2965bfdb4545.gif)

   Intellij will start a new project with POM.xml file being already open which looks something like this:

   ![image](https://user-images.githubusercontent.com/77421349/109768414-d2fe7580-7c33-11eb-95f8-34cd1c4c9425.png)

<h3 id="pom">Editting the POM.xml</h3>

In order to edit the POM.xml smoothly, first, we need to know what are the dependencies that we will be using for our project. Let say we are doing a simple Deeplearning4j project, we will need to add `deeplearning4j-core` and `nd4j-native-platform` to the POM.xml file. Follow the steps below to add the two dependencies into the project:
1. <h4 id="cies">Add <code>&lt;dependencies&gt;</code> and <code>&lt;dependencies&gt;</code> tag in the POM.xml file.</h4>

   Luckily, using Intellij makes thing easier! We just need to write the first few letters (including `<`) then Intellij will give suggestion and we just need to press `enter` as follows:

   ![dependencies](https://user-images.githubusercontent.com/77421349/109774676-95054f80-7c3b-11eb-9705-d269063243fe.gif)

2. <h4 id="cy">Add <code>&lt;dependency&gt;</code> and <code>&lt;dependency&gt;</code> tag in between the <code>dependencies</code> tag.</h4>

   ![dependency](https://user-images.githubusercontent.com/77421349/109775199-2b397580-7c3c-11eb-95b6-ec90f255e1f7.gif)

3. <h4 id="artifact">Add artifact ID, group ID and the version of the dependency that we want to include in the project in between of the <code>dependency</code> tag.</h4>
    
   We can search for the artifact ID, and the group ID in this website https://mvnrepository.com. In short, group ID is the unique name of the group that created the project and artifact ID is a unique name of the project.

   Other interesting thing about the the group ID and the artifact ID is, their names are used as directory in the Maven repository. Let us take a look at this link https://mvnrepository.com/artifact/org.deeplearning4j/deeplearning4j-core/1.0.0-beta7. 

   ![image](https://user-images.githubusercontent.com/77421349/109781583-03014500-7c43-11eb-8da9-51f56c3cb7eb.png)

   To add an **artifact ID**, simply type the name of the **artifact ID** of the dependency in between the `artifactId` tag. Again, just type the first few letters, and Intellij will give some suggestion(for the **artifact id**, **group id** as well as the **version**) that we can choose from. 

   ![artifactId](https://user-images.githubusercontent.com/77421349/109783417-f0880b00-7c44-11eb-92cf-0407aee4c618.gif)

   To add another dependency, just repeat **step 2** to **step 3**. Make sure the dependency tags are in between the dependencies tags.

4. <h4 id="maven">Click the `m` logo at the top right corner of your Intellij to load maven changes.</h4>

   ![maven button](https://user-images.githubusercontent.com/77421349/109785035-a869e800-7c46-11eb-9f81-d4f9d694694e.gif)

   Wait for Intellij to resolve the dependencies. Note that the process may take some times, since the dependencies are being downloaded from the Maven repository.

5. **Once all the dependencies are resolved, we can import the library that we want from the dependencies that we added in the POM.xml file**

   ![import library](https://user-images.githubusercontent.com/77421349/109785915-96d51000-7c47-11eb-9052-ee7a60c6aa16.gif)

### Key Takeaway

With Maven, we can manage our project efficiently. We can add some other dependencies and we can change the version of the dependencies. Make sure the dependencies are compatible with each other.


 



