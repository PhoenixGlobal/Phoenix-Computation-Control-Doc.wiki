## Workflow for creating a classification algorithm job
***
### 1. [Go to Phoenix Layer2 Computation](https://computation.phoenix.global/)

### 2. Enter the job list page
![Step 2 screenshot](https://images.tango.us/workflows/d1ee17c7-cf59-4394-9bd7-b02e5827b5fe/steps/df9f22ea-4ebe-41dd-b828-46b2597c3dbc/136f8b1d-ecaf-4a90-8110-2c22043b12be.png)

### 3. Click on Create a new job
![Step 3 screenshot](https://images.tango.us/workflows/d1ee17c7-cf59-4394-9bd7-b02e5827b5fe/steps/eaf01e45-636c-443e-8b17-50219e425dfc/522071b8-ec27-4759-80c3-05db92c7d3ce.png)

### 4. Input job name
![Step 2 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/9b1885b2-51d4-4c91-a06d-edcb586ea570/7f8a87ad-9cdd-400e-a576-832b728b86da.jpeg)

### 5. Choose a computation type
Choose decision tree, logistic regression or svm as computation type
![Step 3 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/9a03d730-95ad-4a83-92fb-f7cc51361d43/d38b0d0f-4c43-41ab-baf5-b8d66e23120d.png)

### 6. Click on ‘Upload a Document’
Upload feature data, target data and testing data(optional) separately. The file must be in .csv format and can only contain regular characters such as letters, numbers, and underlines. The feature data and testing data should have the same number of columns.

The sample data is as follows:  
[feature data](./files/breast-cancer-wisconsin_training_feature_dataset.csv), [target data](./files/breast-cancer-wisconsin_training_target_dataset.csv), [testing data](./files/breast-cancer-wisconsin_testing_dataset.csv).

![Step 4 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/0d851990-d771-43b8-8053-265f8f17cf6a/3dce3eb6-dcda-4044-8ef6-4f5ad6971511.png)

### 7. Click on Submit
![Step 5 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/c227b7e2-dd4a-4b47-acb1-01c03dea9938/19ef4b95-bc93-4b61-98af-a21ac9b25f42.png)

### 8. Click on Check
Enter the job list page and click the check button.
![Step 6 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/92ac7ecb-c5ee-4901-85e0-9365b389cd5d/831538fa-6755-4974-8389-a2548c723981.png)

### 9. View the result
Wait for a while, The training model and testing results will be uploaded to ipfs, you can access them by clicking the links.
![Step 7 screenshot](https://images.tango.us/workflows/765034dd-39e9-4257-bcaa-9f7ed4c9617d/steps/a9665d5a-fc52-46be-af8d-bce3813dbc13/af926276-f93d-4c27-a1b2-134ea4e73c95.png)

## Workflow for creating a clustering algorithm job
***
### 1. [Go to Phoenix Layer2 Computation](https://computation.phoenix.global/)
The first four steps are the same as creating a classification algorithm

### 2. Choose a computation type
Choose a clustering algorithm from birch clustering, k-means clustering, spectral clustering
![Step 2 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/e5c612b9-5d23-4add-8316-23d43da2082f/969fdb65-8d53-4ee5-ba80-6f04bc50c011.png)

### 3. Upload the training feature dataset
The clustering algorithm only needs to upload the feature dataset
![Step 3 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/9911a633-cbf1-4cb0-81f3-d3906a4e08bd/8ef516cc-9bfb-4752-acc0-ace919b85cab.png)

### 4. Click on Submit
![Step 4 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/d0143330-22dd-4a53-8cb0-88d7727e292c/4864abd2-48a0-4162-8719-0201b0764f55.png)

### 5. Click on Check
Go to the job list page to find the job you just created, and click the check button
![Step 5 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/340f5d0f-7c8a-45ea-a762-e4fb38708979/75422d5e-b628-4c77-9f4c-7b40f969bfbd.png)

### 6. View the result
Wait for a while, the trained model and clustering results will be uploaded to the blockchain. You can access them by clicking the links
![Step 6 screenshot](https://images.tango.us/workflows/153ed2fa-0e73-43b3-b56f-9b2b1450357d/steps/ae7d8f7f-865a-4907-b5bc-28addb47ef7a/8dd2dc49-a438-461d-8f6a-25aa785004be.png)
