This guide will demonstrate a walkthrough on how to install Plotly extension for Jupyter Lab. Jupyter Lab requires Plotly extension to render its graph because it uses Javascript.

## Steps
1. Go to terminal and activate the environment using:

`conda activate [your_environment_name]`

![image](https://user-images.githubusercontent.com/49669630/107105832-4e524e80-6863-11eb-8cf4-2104aa6397e0.png)

2. After environment activation, install plotly extension into the specific environment by typing:

`jupyter labextension install jupyterlab-plotly`

![image](https://user-images.githubusercontent.com/49669630/107105733-c66c4480-6862-11eb-9ef6-171026c63713.png)

3. Relaunch JupyterLab again. It should work by now. 
![image](https://user-images.githubusercontent.com/49669630/107105791-0f23fd80-6863-11eb-84cb-c2a3a301e899.png)

**References**:
* https://stackoverflow.com/questions/54064245/plot-ly-offline-mode-in-jupyter-lab-not-displaying-plots