### Step-by-step Solutions:

In this section, we will learn how to create a new Maven project from scratch. So, get your Intellij ready, and we will start right away!

Things covered in this section:
- <a href="#mp">Creating a new Maven project</a>
- <a href="#pom">Editing the POM.xml file</a>

<h3 id="mp">Creating a new Maven project</h3>

1. To start a new Maven project, simply click `New Project>Maven` and choose `liberica-1.8` for the project SDK. Then put any name of your project as follows:

   ![maven](https://user-images.githubusercontent.com/77421349/109761905-3afc8e00-7c2b-11eb-905b-2965bfdb4545.gif)

   Intellij will start a new project with POM.xml file being already open which looks something like this:

   ![image](https://user-images.githubusercontent.com/77421349/109768414-d2fe7580-7c33-11eb-95f8-34cd1c4c9425.png)

<h3 id="pom">Editting the POM.xml</h3>

In order to edit the POM.xml smoothly, first, we need to know what are the dependencies that we will be using for our project. Let say we are doing a simple Deeplearning4j project, we will need to add `deeplearning4j-core` and `nd4j-native-platform` to the POM.xml file. Follow the steps below to add the two dependencies into the project:
1. Put `<dependencies>` and `</dependencies>` tag in the POM.xml file.
   Luckily, using Intellij makes thing easier! We just need to write the first few letter (including `<`) then Intellij will give suggestion and we just need to press `enter` as follows:

   ![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/77421349/109771638-03e0a980-7c38-11eb-9765-ddf1b6b642a5.gif)
 



