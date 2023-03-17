## Workflow for creating a classification algorithm job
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
Wait for a while, The training model and testing results will be uploaded to ipfs, you can access them by clicking the links.
![Step 7 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/a9665d5a-fc52-46be-af8d-bce3813dbc13/af926276-f93d-4c27-a1b2-134ea4e73c95.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)

## Workflow for creating a clustering algorithm job
***
### 1. [Go to Phoenix Layer2 Computation](https://computation.phoenix.global/)
The first four steps are the same as creating a classification algorithm

### 2. Choose a computation type
Choose a clustering algorithm from birch clustering, k-means clustering, spectral clustering
![Step 2 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/e5c612b9-5d23-4add-8316-23d43da2082f/c52f0d93-c7ea-41a2-be5d-3da267bc75cc.png?crop=focalpoint&fit=crop&fp-x=0.2701&fp-y=0.5301&fp-z=2.1365&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)

### 3. Upload the training feature dataset
The clustering algorithm only needs to upload the feature dataset
![Step 3 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/9911a633-cbf1-4cb0-81f3-d3906a4e08bd/8ef516cc-9bfb-4752-acc0-ace919b85cab.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)

### 4. Click on Submit
![Step 4 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/d0143330-22dd-4a53-8cb0-88d7727e292c/5193a213-4e49-4aad-af58-c4e1115462c0.png?crop=focalpoint&fit=crop&fp-x=0.4978&fp-y=0.7520&fp-z=2.1176&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)

### 5. Click on Check
Go to the job list page to find the job you just created, and click the check button
![Step 5 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/340f5d0f-7c8a-45ea-a762-e4fb38708979/2c586e3d-a858-4cf5-ba1f-5ba9dcd3e4e4.png?crop=focalpoint&fit=crop&fp-x=0.8514&fp-y=0.3660&fp-z=2.9436&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)

### 6. View the result
Wait for a while, the trained model and clustering results will be uploaded to the blockchain. You can access them by clicking the links
![Step 6 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/ae7d8f7f-865a-4907-b5bc-28addb47ef7a/8dd2dc49-a438-461d-8f6a-25aa785004be.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&blend-align=bottom&blend-mode=normal&blend-x=800&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmsucG5n)
