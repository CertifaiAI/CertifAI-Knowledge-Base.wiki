## Step-by-step Solutions:

`.properties` is a file extension for files mainly used in Java to store the configurable parameters of an application. 
In <a href="https://github.com/CertifaiAI/TrainingLabs">TrainingLabs</a>, we use the config.properties file to store the URL link to the pretrained model and the dataset, as well as the path to the local directory.

The file can be access in `TrainingLabs > dl4j-cv-labs > src > main > resources > config.properties` as in the image below:

![](https://user-images.githubusercontent.com/77421349/109098994-45b3b080-775d-11eb-89d5-a90aaa34d3b3.png)

Inside the config.properties file, we will find something like this:

![](https://user-images.githubusercontent.com/77421349/109098995-464c4700-775d-11eb-9be5-36061b8c5010.png)

Later, when we want to call the value of the property inside the config.properties file, we can call the key of that particular property as follows:

![](https://user-images.githubusercontent.com/77421349/109098991-451b1a00-775d-11eb-849c-71e192842179.png)

In the image below, we are calling the **dl4j_home.data** property which maps to the value **.deeplearning4j/data**. Calling a property that is not listed inside the config.properties will lead to NullPointerException since the pointer is not pointing at anything. For example, instead of **dl4j_home.data**, I call **dl4j_home.dat** which is not listed in the config.properties file as follows:

![](https://user-images.githubusercontent.com/77421349/109098985-43e9ed00-775d-11eb-95b5-4f9a733de310.png)

Running the code will results as follows:
![](https://user-images.githubusercontent.com/77421349/109098988-44828380-775d-11eb-80c4-0e4b554c090f.png)

### Key Takeaway 
Please make sure the property is registered properly inside the config.properties file, and avoid from any typo when calling the property.


