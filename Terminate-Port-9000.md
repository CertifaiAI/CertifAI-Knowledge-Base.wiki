# Step by Step Solutions

### Step 1->open command line and type netstat -ano | findstr 9000
This step will check if port 9000 being used by another program.

![](https://github.com/NazurahK0501/image/blob/main/terminate%20port%20%229000%22/net%20status.png)

The red circled area shows the PID(process identifier). It is used to locate which PID process that your port is/are running

### Step 2->In command line, type taskkill /PID [PID] /F 

This step will terminate the current running program.

![](https://github.com/NazurahK0501/image/blob/main/terminate%20port%20%229000%22/terminate%20network.png)

Lastly to check whether the operation is succeed or not, you can re-running step 1. If it was successful, you will not getting result from running Step 1
