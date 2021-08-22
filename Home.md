Welcome to the UM-hackathon Sample Azure Platform Run!

# **Classify Seedlings with Azure Custom Vision**

Rob's Robot Farm (RRF) has just handed over access to a sample of one of their existing datasets - images of seedlings for a variety of crops and weeds. Your challenge is to train a seedling image classifier using Custom Vision.

The seedling classifier has a huge value to RRF. By being able to automatically determine the species of a seedling, RRF will be able to track the progress of each crop. Additionally, identifying weeds will allow the robots to apply highly targeted herbicide which decreases intensive manual labor costs, catches more weeds earlier in their development and reduces strain on the environment. This makes the accuracy of the model important, as misidentifying plants might result in them being removed when they shouldn't.


[![Custom Vision Video](https://www.youtube.com/watch?v=Kg4nKWDo6OQ)]

## Exercise 1 - Prerequisites

Before we continue, we need to make sure we have everything ready.

**Tasks**

1. Make sure you have access to the Azure portal. 
2. Download dataset on local system. Download the seedlings dataset and scripts. After you've unzipped this, there should be four folders of data, and 
   two Python scripts. For this exercise, we only care about the first folder.
3. Create resourcegroup.
4. Create a Custom Vision resource in the Azure portal and set up your classification project from customvision.ai. Create Azure Custom Vision Service

### Helpful resources
* Azure portal documentation
* https://docs.microsoft.com/en-us/azure/cognitive-services/custom-vision-service/
* https://docs.microsoft.com/en-us/learn/browse/?terms=%22Custom%20Vision%22
* https://docs.microsoft.com/en-us/samples/browse/?products=azure&term=vision&terms=%22Custom%20Vision%22
* Rock-paper-scissors - Code Samples | Microsoft Docs

## Exercise 2 - Quick Train
  We'll start with a small sample of data and train our first model in Custom Vision. Custom Vision makes it very easy to take a no code approach to 
  create a computer vision model simply from annotated data.

### Tasks
* Upload training images to the Custom Vision project. Take the images from the first folder. Tag them as the subfolder name - this is the type of 
  seedling the image is of. Note that you can select multiple files at once, so this should be a quick process.
  1. Create project inside custom vision portal
  2. Upload Images inside of project
* Start a quick train and review the results - how successful does this model on sample data look? What do the precision, recall and AP metrics mean?
  1. Train the images dataset

### Helpful resources

* Quickstart: Build a classifier with the Custom Vision website - Azure Cognitive Services | Microsoft Docs
  https://www.youtube.com/watch?v=rP6VcSL2KxY


## Exercise 3 - Publish Your Model

Now that you've trained a model, we'll use it for inference by publishing it as a secured API endpoint. After we've published it, we'll test it first by manually uploading new data to simulate a worker taking pictures of new seedlings in the field, and demonstrate the ability to easily add new images into the training set.

### Tasks
* Publish this model iteration. By publishing a Custom Vision model, you'll be able to easily send test images from any language or application and get predictions back. Take note of the prediction endpoint URL and prediction key for later.
* Use the quick test functionality to test the images in the sample folder. Are there any common misclassifications or attributes of an image that change how it is classified?
* Tag the predicted images as the correct class (Scentless Mayweed). You should see them appear in the set of training images.

Link: Result of train image dataset, publishing and testing

### Helpful resources

* Quickstart: Build a classifier with the Custom Vision website - Azure Cognitive Services | Microsoft Docs

## Recap
Throughout this challenge, we've used Custom Vision to help solve a key business problem for Rob's Robot Farm - identifying weed and crop seedlings. We've used both the simple web UI and easy to integrate API to train a good image classification model in a short amount of time.

### A few more Custom Vision links:

* Object detection problems
* Deploying to the edge using a variety of export options
   1. Tensorflow for Android
   2. CoreML for iOS
   3. ONNX for Windows ML
   4. A Docker container for any Windows or Linux machine


