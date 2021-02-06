# Step-by-Step Solutions:
1. Replace the line of code:

`UIServer ServerBoard = UIServer.getInstance();`

with:

`VertxUIServer ServerBoard = VertxUIServer.getInstance(9001, false, null);`

![image](https://user-images.githubusercontent.com/49669630/107118415-d8c69c80-68bb-11eb-8c05-6510f4a6fcef.png)

Here, we choose to launch UIServer on port 9001. You can modify it into other port too, provided the port is not in use by another program.

![image](https://user-images.githubusercontent.com/49669630/107118398-c187af00-68bb-11eb-9d55-8881608c9044.png)


2. You can check whether a port is in use by another program in Windows by launching cmd (command line interface) and typing:

`netstat -a -n -o | find "9000"`

* note: 9000 is the port that we are inspecting through this line. You can change the port number to whichever that you wished.
