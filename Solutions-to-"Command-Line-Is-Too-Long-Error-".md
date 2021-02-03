# Solutions to "Command Line Is Too Long Error"

## Scenario:
During initial setup of IntelliJ and first time of running a Java script, it might failed to run due to "command line is too long" error. Similar error notifications popped up on IntelliJ interface as below:

![image](https://user-images.githubusercontent.com/49669630/106744302-8a669300-665a-11eb-9622-4238d0fa1fb1.png)

## Explanations of Issue
Default setting of IntelliJ IDEA for "Shorten command line" is **none**. This means that [IntelliJ IDEA will not shorten a long classpath. If the command line exceeds the OS limitation, IntelliJ IDEA will be unable to run your application and will display a message suggesting you to specify the shortening method.](https://www.jetbrains.com/help/idea/run-debug-configuration-application.html) Command line too long causes Java file to be unable to compile and execute. Solution is to change the "Shorten command line" setting to "classpath file" instead of "none"

## Step-by-step Solutions
1. Go to task bar and hover over "Run".
2. Click "Edit Configurations"

![image](https://user-images.githubusercontent.com/49669630/106746670-cfd88f80-665d-11eb-9ee2-2ab5d453f338.png)

3. Click the cell beside "Shorten command line"
4. Select "classpath file"

![image](https://user-images.githubusercontent.com/49669630/106746934-31006300-665e-11eb-9a90-96a79b772bcf.png)

5. Click "Apply" and then "OK"
6. Rerun the script. The script should be successfully compiled and run without this error.

## Corresponding Issue:
[COMMON ISSUES: COMMAND LINE IS TOO LONG ERROR](https://github.com/CertifaiAI/certifai-wiki/issues/3)

## Solution Reference:
https://stackoverflow.com/questions/6381213/idea-10-5-command-line-is-too-long