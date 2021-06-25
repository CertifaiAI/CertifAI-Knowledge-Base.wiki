## Step-by-step solutions
1. Find the UIServer code in your script.

![image](https://user-images.githubusercontent.com/76682536/109266572-33ac3d80-7843-11eb-8341-41cc7d907677.png)

2. Replace the `StatsStorage storage = new InMemoryStatsStorage();` to `StatsStorage storage = new FileStatsStorage(new File("myNetworkTrainingStats.dl4j"));` *Note: filename could be any*

![image](https://user-images.githubusercontent.com/76682536/109268008-6820f900-7845-11eb-8371-7139c61b9974.png)

3. Run the script. Upon finish, you will see a file `myNetworkTrainingStats.dl4j` is created.

![image](https://user-images.githubusercontent.com/76682536/109267177-1af05780-7844-11eb-8272-c289675db7c4.png)

4. Create a class that read in the files. The main functions may look like this
```
      public static void main(String[] args) throws Exception
      {
          StatsStorage statsStorage = new FileStatsStorage(new File("myNetworkTrainingStats.dl4j"));    
          UIServer uiServer = UIServer.getInstance();
          uiServer.attach(statsStorage);
          System.in.read();
      }
```

5. Run the code just created above and you may see the url in the run column.

![image](https://user-images.githubusercontent.com/76682536/109267821-285a1180-7845-11eb-91be-4de30f38b4ee.png)

6. Click the url, and you will see the UIServer pop up in browser.

![image](https://user-images.githubusercontent.com/76682536/109267918-46c00d00-7845-11eb-995d-a11e19b1e9b5.png)

