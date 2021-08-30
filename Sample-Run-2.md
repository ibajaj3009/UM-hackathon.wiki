Before starting sample run, lets explore about Azure Machine Learning Service:
[What is Azure Machine Learning Service](https://www.youtube.com/watch?v=X7GR4ANn45s&t=315s)

# Using Regression Algorithms to Predict Bike Share Rentals

The [Developer's Intro to Data Science course](https://www.youtube.com/playlist?list=PLlrxD0HtieHjDop2DtiCmwTTcrlwKAVHE) contains the Azure Machine Learning Step by Step detail.

## Setup
In this course, we walk you through Azure Machine Learning Studio. 

Below you will find high level instructions for setting up your local and cloud environments, with links to the videos that walk you through them. 

NOTE:  
If you want to run everything in your Azure Machine Learning environment in the browser, you can skip the Visual Studio Code setup. You will have to modify the code provided in this repo to combine the Visual Studio Code notebook and Azure Machine Learning notebook.

### Azure Machine Learning
This course requires an active Azure subscription and an Azure Machine Learning resource at Enterprise level. Here are some high level steps with references for more information on how to get started:
1. [Create an Azure Account](https://docs.microsoft.com/en-us/learn/modules/create-an-azure-account/): This Microsoft Learn module will walk you through creation and Azure account using the free subscription. If you already have account , then sign into the account and start creating Azure Machine Learning Step 2.
2. [Create an Azure Machine Learning resource](https://www.youtube.com/watch?v=c1MIP4zbdto&list=PLlrxD0HtieHjDop2DtiCmwTTcrlwKAVHE&index=8&t=0s): This is a video from the course that walks you through creating an Enterprise Azure Machine Learning resource.
  - For more information on Azure Machine Learning, you can find additional resources on the [Azure Machine Learning developer resource page](http://aka.ms/AzureMLGettingStarted)

## Azure Machine Learning Studio
When it's time to migrate over to Azure Machine Learning Studio, you will need to upload a few things to a Notebook folder in the studio:
- The [scripts from the forecast](https://github.com/ibajaj3009/c9-dev-intro-data-science/tree/main/regression-with-bikes/forecast) folder.
- The [dataset bike-no-horizon.csv](https://github.com/ibajaj3009/c9-dev-intro-data-science/blob/main/regression-with-bikes/bike-no-horizon.csv).

If you want the completed code for this course to run in Azure Machine Learning Studio you can find it in the [Bike Share in Azure Machine Learning notebook](https://github.com/microsoft/c9-dev-intro-data-science/blob/main/regression-with-bikes/bike-share-aml.ipynb) in this repo.

### Useful Resources

These are all of the links from the `Useful Resources` slide in the first video of this course, as well as the links that are highlighted throughout other videos.

- [ Microsoft Learn Collection](http://www.aka.ms/DevIntroDS_Learn)
- [Slides](https://slidedecks.blob.core.windows.net/ch9slides/DevIntroToDS.pdf)
- [Videos on YouTube](https://www.youtube.com/playlist?list=PLlrxD0HtieHjDop2DtiCmwTTcrlwKAVHE)
- [Videos on Channel 9](https://channel9.msdn.com/Series/Dev-Intro-to-Data-Science)
- [The Data Science Lifecycle](http://www.aka.ms/DataScienceLifecycle)
- [Machine Learning Algorithm Cheat Sheet](http://www.aka.ms/AlgorithmCheatSheet)
- [Automated Machine Learning Overview](http://www.aka.ms/AutomatedML)
- [Azure Machine Learning Serivce Product Page](http://www.aka.ms/AMLservice)
- [Auto Machine Learning Tutorial with Featurization](http://www.aka.ms/AutoMLfeaturization)
- [Selecting a Machine Learning Algorithm](http://www.aka.ms/SelectAlgos)
- [Model interpretability in Azure Machine Learning](http://www.aka.ms/ModelInterpretability)
- [Getting Started with Azure Machine Learning](http://www.aka.ms/AzureMLGettingStarted)
- [Getting Started with Python in Visual Studio Code](http://www.aka.ms/PythonInVSCode)
- [Setting up Jupyter notebooks in Visual Studio Code](http://www.aka.ms/DataScienceInVSCode)
- [Getting Started with the Azure Machine Learning SDK](http://www.aka.ms/IntroToAzureMLSDK)
- [Creating a Datastore with Azure Machine Learning](http://www.aka.ms/AzureMLDatastore)
- [A usable sample of the Auto Machine Learning Config Class](http://www.aka.ms/AutoMLConfig-Class)
- [A usable sample of the Auto Machine Learning Config Class](http://www.aka.ms/AutoMLConfig-Class)
- [An Auto Machine Learning Tutorial](http://www.aka.ms/IntroToAutoML)
- [Evaluating a Machine Learning Model with Azure](http://www.aka.ms/EvaluateModel)
- [Deploying a Machine Learning Model with Azure](http://www.aka.ms/DeployModel)
- [Predict values with regression](https://www.youtube.com/watch?v=FWmdMkvWqAU)
- [Time Series Forecasting](https://www.youtube.com/watch?v=mGr_c2UnOUI)




-----------------------Not to refer for now-------------------

### Visual Studio Code Local Environment
This course demonstrates how to write Python code in Visual Studio Code and connect that to Azure Machine Learning. 

1. Download and install software:
  - [Visual Studio Code](https://code.visualstudio.com/Download)
  - [Python](https://www.python.org/downloads/)
  - [Anaconda](https://www.anaconda.com/products/individual)
2. Create an Anaconda environment with Python
3. Install the [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python), [Azure Account](https://marketplace.visualstudio.com/items?itemName=ms-vscode.azure-account), and [Azure Machine Learning](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.vscode-ai) Visual Studio Extensions.
4. Sign in to Azure using the Visual Studio Code command palette.
5. Create an `.ipynb` file, open it, and verify that it opens in notebook form.
6. Import the following packages in the notebook file you just created:
  - `azureml.core`
  - `pandas as pd`
  - `numpy as np`
  - `logging`
7. Verify that the Azure Machine Learning SDK is working by running the following code in your notebook file:
  - `print('AzureML SDK Version:", azureml.core.VERSION)`

Note:  
The [setting started with Python in Visual Studio Code](www.aka.ms/PythonInVSCode) docs have extensive steps for setting up your local environment. And you can watch the videos from this course on [setting up your local environment](https://www.youtube.com/watch?v=5E3WMb8_T3s&list=PLlrxD0HtieHjDop2DtiCmwTTcrlwKAVHE&index=8), [getting Jupyter notebooks and AzureML SDK working in Visual Studio Code](https://www.youtube.com/watch?v=ilFYqD2SR4k&list=PLlrxD0HtieHjDop2DtiCmwTTcrlwKAVHE&index=9) and [making sure your specific Azure Machine Learning resource is connected to your local environment](https://www.youtube.com/watch?v=tgz3uxxbj4I&list=PLlrxD0HtieHjDop2DtiCmwTTcrlwKAVHE&index=10).
 
## Visual Studio Code Development
At the beginning of this course we write and run our code locally in Visual Studio Code. Before you can started in Visual Studio Code, you need to have already completed all of the setup steps above. 

Additionally, you should download:
- Your `config.json` file from your specific Azure Machine Learning resource, [as seen in the course video 10](https://www.youtube.com/watch?v=tgz3uxxbj4I&list=PLlrxD0HtieHjDop2DtiCmwTTcrlwKAVHE&index=10).
- The [dataset bike-no.csv](bike-no.csv)
  - This dataset comes from the [Forecast demand with automated machine learning tutorial](https://docs.microsoft.com/en-us/azure/machine-learning/tutorial-automated-ml-forecast) on Microsoft Automated ML docs.

If you want the completed code for this course to run in Visual Studio Code you can find it in the [Bike Share in Visual Studio Code notebook](bike-share-vscode.ipynb) in this repo.

-----------------------------------
