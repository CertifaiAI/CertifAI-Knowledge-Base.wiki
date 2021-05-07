## Why Does This Happen?
This issue happens due to the Windows terminal limit for the amount of words per row, it only occurs in Windows (since Linux or Mac has almost no limit to the length of the command line) 
- In java you include jar libraries by specifying them on the command line ```java -jar a.jar;b.jar;c.jar your.main.Class``` which leads to really long java commands in things as complex as DL4J. 

## Step-by-step Solutions to Shorten Command Line for a Particular File
1. Go to task bar and hover over "Run".
2. Click "Edit Configurations"

![image](https://user-images.githubusercontent.com/49669630/106746670-cfd88f80-665d-11eb-9ee2-2ab5d453f338.png)

3. Click the cell beside "Shorten command line"
4. Select "classpath file"

![image](https://user-images.githubusercontent.com/49669630/106746934-31006300-665e-11eb-9a90-96a79b772bcf.png)

5. Click "Apply" and then "OK"
6. Rerun the script. The script should be successfully compiled and run without this error.

## Step-by-step Solutions To Shorten Command Line by Default
1. Go to task bar and hover over "Run".
2. Click "Edit Configurations"

![image](https://user-images.githubusercontent.com/49669630/106746670-cfd88f80-665d-11eb-9ee2-2ab5d453f338.png)

3. On left navigation bar, click "Templates" > "Application, and click the dropdown button beside "Shorten command line" and select "classpath file" 

![image](https://user-images.githubusercontent.com/49669630/107117394-0eb45280-68b5-11eb-8b51-7f0395bfe4d6.png)

3.1 If your interface is this, click the "Modify options" and select "Shorten command line" 
![image (2)](https://user-images.githubusercontent.com/59526258/109256357-d3140500-7830-11eb-9a30-9b01c59dff85.png)

4. Click "Apply" and then "OK"
5. Rerun the script. The script should be successfully compiled and run without this error. This should shorten command line by default for other scripts too.