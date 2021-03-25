Sometimes, one might wants to change the kernel in the Jupyter Notebook. This guide shows how one can do so.

## Step-by-step Guide
0. One important requirement for this Wiki to works is for both the environments to have `ipykernel` installed. You can do so by 

`source activate myenv` <br>
`conda install ipykernel`

1. Go to the first environment and install a `Python (myenv)` kernel in it with the following:

`source activate myenv`<br>
`python -m ipykernel install --user --name myenv --display-name "Python (myenv)"`
<br>
<br>
![image](https://user-images.githubusercontent.com/49669630/112431625-b65ce580-8d7a-11eb-9ab1-ff4095375f94.png)

2. Then go to the second environment and install another kernel:

`source activate other-env`<br>
`python -m ipykernel install --user --name other-env --display-name "Python (other-env)"`
<br>
<br>
![image](https://user-images.githubusercontent.com/49669630/112431683-ca084c00-8d7a-11eb-84c7-77d1c84d95e2.png)

Now if you open Jupyter Notebook, you will be able to change the kernel by following the image below.
<br>
![image](https://user-images.githubusercontent.com/49669630/112431923-18b5e600-8d7b-11eb-9652-daa2674594c8.png)

You can double whether the right kernel is selected by using the following code. It will print out the environment that the kernel is operating on. <br>
`import sys`<br>
`sys.executable`
<br>
<br>
<br>
![image](https://user-images.githubusercontent.com/49669630/112432124-67638000-8d7b-11eb-86a0-baf7b8ea5b07.png)

**Reference**
https://ipython.readthedocs.io/en/stable/install/kernel_install.html