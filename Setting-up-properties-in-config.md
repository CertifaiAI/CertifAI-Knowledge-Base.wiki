## Step-by-step Solutions:

.properties is a file extension for files mainly used in Java to store the configurable parameters of an application. In <a href="https://github.com/CertifaiAI/TrainingLabs">TrainingLabs</a>, we use the config.properties file to store the URL link to the pretrained model and the dataset, as well as the path to the local directory. The file can be access in TrainingLabs > dl4j-cv-labs > src > main > resources > config.properties as in the image below:

![](https://github.com/muhammad-amirul-96/images/blob/main/config.png?raw=true)

Inside the config.properties file, we will find something like this:

![](https://github.com/muhammad-amirul-96/images/blob/main/config_example.png?raw=true)

Later, when we want to call the value of the property inside the config.properties file, we can call the key of that particular property as follows:

![](https://github.com/muhammad-amirul-96/images/blob/main/call_key.png?raw=true)

In the image below, we are calling the **dl4j_home.data** property which maps to the value **.deeplearning4j/data**. Calling a property that is not listed inside the config.properties will lead to NullPointerException since the pointer is not pointing at anything. For example, instead of **dl4j_home.data**, I call **dl4j_home.dat** which is not listed in the config.properties file as follows:

![](https://github.com/muhammad-amirul-96/images/blob/main/Screenshot%20from%202021-02-18%2012-56-33.png?raw=true)

Running the code will results as follows:
![](https://github.com/muhammad-amirul-96/images/blob/main/Screenshot%20from%202021-02-18%2013-01-12.png?raw=true)

### Key Takeaway 
Please make sure the property is registered properly inside the config.properties file, and avoid from any typo when calling the property.


