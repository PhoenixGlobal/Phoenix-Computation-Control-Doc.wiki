# [Workflow for creating a machine learning job]
***
### 1. [Go to Phoenix Layer2 Computation](https://computation.phoenix.global/)

### 2. Enter the job list page
![Step 2 screenshot](https://images.tango.us/workflows/d1ee17c7-cf59-4394-9bd7-b02e5827b5fe/steps/df9f22ea-4ebe-41dd-b828-46b2597c3dbc/f76b0a9a-c76e-4357-a83f-915f2d726f30.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&fp-z=1.0000&w=1200&mark-w=0.2&mark-pad=0&mark64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n&ar=1920%3A944)

### 3. Click on Create a new job
![Step 3 screenshot](https://images.tango.us/workflows/d1ee17c7-cf59-4394-9bd7-b02e5827b5fe/steps/eaf01e45-636c-443e-8b17-50219e425dfc/522071b8-ec27-4759-80c3-05db92c7d3ce.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&fp-z=1.0000&w=1200&mark-w=0.2&mark-pad=0&mark64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n&ar=1312%3A278)

### 4. Input job name
![Step 2 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/9b1885b2-51d4-4c91-a06d-edcb586ea570/7f8a87ad-9cdd-400e-a576-832b728b86da.jpeg?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)


### 5. Choose a computation type
Choose decision tree, logistic regression or svm as computation type
![Step 3 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/9a03d730-95ad-4a83-92fb-f7cc51361d43/d38b0d0f-4c43-41ab-baf5-b8d66e23120d.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)


### 6. Click on ‘Upload a Document’
Upload feature data, target data and testing data(optional) separately. The file must be in .csv format and can only contain regular characters such as letters, numbers, and underlines. The feature data and testing data should have the same number of columns.

The sample data is as follows:  
[feature data](./files/breast-cancer-wisconsin_training_feature_dataset.csv), [target data](./files/breast-cancer-wisconsin_training_target_dataset.csv), [testing data](./files/breast-cancer-wisconsin_testing_dataset.csv).

![Step 4 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/0d851990-d771-43b8-8053-265f8f17cf6a/3dce3eb6-dcda-4044-8ef6-4f5ad6971511.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)


### 7. Click on Submit
![Step 5 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/c227b7e2-dd4a-4b47-acb1-01c03dea9938/19ef4b95-bc93-4b61-98af-a21ac9b25f42.png?crop=focalpoint&fit=crop&fp-x=0.4978&fp-y=0.8310&fp-z=2.1176&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)


### 8. Click on Check
Enter the job list page and click the check button.
![Step 6 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/92ac7ecb-c5ee-4901-85e0-9365b389cd5d/831538fa-6755-4974-8389-a2548c723981.png?crop=focalpoint&fit=crop&fp-x=0.7305&fp-y=0.4116&fp-z=2.0000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)


### 9. View the result
The training model and testing results will be uploaded to ipfs, you can access them by clicking the links.
![Step 7 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/a9665d5a-fc52-46be-af8d-bce3813dbc13/af926276-f93d-4c27-a1b2-134ea4e73c95.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)
