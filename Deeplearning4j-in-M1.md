# Initial Setup
1. Open terminal information details.
![](https://user-images.githubusercontent.com/81958029/122193814-65ffaa80-cec7-11eb-9627-c3e56fff2d0d.png)
&nbsp;

2. Change the duplicated terminal name to _Rosetta_.
![](https://user-images.githubusercontent.com/81958029/122194348-efaf7800-cec7-11eb-9495-8942c1804acf.png)
&nbsp;

3. Right-click on Rosetta, select _Get Info_.
![](https://user-images.githubusercontent.com/81958029/122194696-41580280-cec8-11eb-98b3-c4d56da0c7e4.png)
&nbsp;

4. Make sure _Open using Rosetta_ is checked to enable the Rosetta environment.
![](https://user-images.githubusercontent.com/81958029/122195039-91cf6000-cec8-11eb-8174-59c721ff485c.png)
&nbsp;

5. Open Rosetta Terminal and install Homebrew using command `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`. Ignore the `(base)` in Rosetta Terminal.
![](https://user-images.githubusercontent.com/81958029/122196425-d1e31280-cec9-11eb-9ae1-71aff22ebd08.png)
&nbsp;

6. Type `brew` in Rosetta Terminal. You should see the output as below.
![](https://user-images.githubusercontent.com/81958029/122196902-3dc57b00-ceca-11eb-8153-e7e2dc1b9485.png)
&nbsp;

7. Type `brew tap bell-sw/liberica` in Rosetta Terminal, and you will see the output as below. Ignore the `(dl4j-arm)` in Rosetta Terminal
![](https://user-images.githubusercontent.com/81958029/122198209-892c5900-cecb-11eb-9ceb-c469e63f2086.png)
&nbsp;

8. Type `brew install --cask liberica-jdk15-full` in Rosetta Terminal.
![](https://user-images.githubusercontent.com/81958029/122198999-3d2de400-cecc-11eb-9d15-84b16210c338.png)
&nbsp;

9. Type `java -version` in Rosetta Terminal. You should see the output below.
![](https://user-images.githubusercontent.com/81958029/122199592-c80ede80-cecc-11eb-9c5d-55dd44168104.png)
&nbsp;

10. Install maven using command `brew install maven`.
![](https://user-images.githubusercontent.com/81958029/122200529-b7ab3380-cecd-11eb-8d23-cbdbde9c7f72.png)
&nbsp;

11. Type `sudo nano ~/.zshrc`, and press enter.
![](https://user-images.githubusercontent.com/81958029/122201046-343e1200-cece-11eb-8d05-f1c11afc0d09.png)
&nbsp;

12. Paste two line below:
* `export JAVA_HOME=/Library/Java/JavaVirtualMachines/liberica-jdk-15-full.jdk/Contents/Home`
* `export MAVEN_OPTS="-Xms8192m -Xmx8192m"` 

    at the bottom of the file. After that, press `control + x`, follow by press `Y`, and press enter.
![](https://user-images.githubusercontent.com/81958029/122330057-0eb01780-cf65-11eb-8155-e5a079dab743.png)
&nbsp;

13. Type `mvn -version` in Rosetta Terminal. The output should be same as below.
![](https://user-images.githubusercontent.com/81958029/122324600-a6a90380-cf5b-11eb-9266-e4aa177fca48.png)
&nbsp;

14. Clone CDLE Training Labs repository using `git clone cd cdle-training-labs`.
 ![](https://user-images.githubusercontent.com/81958029/122331666-c7775600-cf67-11eb-8ec9-017ba2eaa898.png)
&nbsp;

15. Type `cd cdle-training-labs` and type `mvn clean install`.
![](https://user-images.githubusercontent.com/81958029/122332010-54221400-cf68-11eb-9dbd-a39ae3d2701f.png)
&nbsp;

16. A Build Success message will shown in Rosetta Terminal once the compilation process is successful.
![](https://user-images.githubusercontent.com/81958029/122332550-2ab5b800-cf69-11eb-9263-7306d9ac3049.png)
&nbsp;

# Compile Java Code using Rosetta Terminal
1. Open CDLE Training Lab repository using IntelliJ.
![](https://user-images.githubusercontent.com/81958029/122332965-fb537b00-cf69-11eb-842b-bcd219929516.png)
&nbsp;

2. Wait the dependencies resolving process done.
![](https://user-images.githubusercontent.com/81958029/122333527-e75c4900-cf6a-11eb-8302-1190fdfcc9ae.png)
&nbsp;

3. Ignore the dependencies error in IntelliJ.
![](https://user-images.githubusercontent.com/81958029/122333733-28ecf400-cf6b-11eb-90f9-ac65dc3b1be8.png)
&nbsp;

4. We need to identify its root folder name, package name and class name for the Java file we want to compile. Let's say we want to run CNN.java in dl4j-cv-labs.
![](https://user-images.githubusercontent.com/81958029/122334447-54bca980-cf6c-11eb-95a0-e7ef69941313.png)
&nbsp;

5. Open the Rosetta Terminal in Application.
![](https://user-images.githubusercontent.com/81958029/122344937-e2eb5c80-cf79-11eb-9e46-8c93a42bbc97.png)

6. Type `cd cdle-training-labs/<root folder name>`. Root folder name can be obtain in Step 4. In my case, I'll run CNN in dl4j-cv-labs.
![](https://user-images.githubusercontent.com/81958029/122345887-f0551680-cf7a-11eb-94aa-44fc5618e27a.png)

7. Type `mvn exec:java -Dexec.mainClass=<package name>.<class name>` in Rosetta Terminal and it will start compiling. Package name and class name can be obtain in Step 4. In my case I'll run CNN in dl4j-cv-labs.
![](https://user-images.githubusercontent.com/81958029/122346832-fd263a00-cf7b-11eb-8022-583cc8c75d93.png)