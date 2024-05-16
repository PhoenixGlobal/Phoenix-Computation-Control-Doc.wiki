## Workflow for creating a alphafold job
***
### 1. [Go to Phoenix SkyNet](https://skynet.phoenix.global/)

### 2. Enter the job list page
![Step 2 screenshot](https://images.tango.us/workflows/d1ee17c7-cf59-4394-9bd7-b02e5827b5fe/steps/df9f22ea-4ebe-41dd-b828-46b2597c3dbc/136f8b1d-ecaf-4a90-8110-2c22043b12be.png)

### 3. Click on Create a new job
![Step 3 screenshot](https://images.tango.us/workflows/d1ee17c7-cf59-4394-9bd7-b02e5827b5fe/steps/eaf01e45-636c-443e-8b17-50219e425dfc/522071b8-ec27-4759-80c3-05db92c7d3ce.png)

### 4. Input job name
![Step 4 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/58479eb7-9a75-4ff8-8c0f-e0fa4e970914/60355e16-22ab-4c24-a87f-5a01ed063d96.png)

### 5. Choose the computation type
Choose Deep Learning first and then Alphafold.
![Step 5 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/1d940c20-c69e-4885-b28b-d9bd22af226f/a1db89e1-16c4-4b16-b21a-b68cf11ab8a4.png)

### 6. Upload a fasta document
Upload a file in *.fasta* format.
![Step 6 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/5f8d578a-c1eb-4190-b731-f75a500360ef/1326ccc4-c141-451c-9090-22fb64706baa.png)

### 7. Set Max Template Date
AlphaFold will search for the available templates before the date specified by the Max Template Date parameter，this could be used to avoid certain templates during modeling.
![Step 7 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/e8d56585-fd6b-4244-901e-c9c5d70b640e/4b6d4ef1-f258-4030-8467-3ce30fe163f1.png)

### 8. Select a preset model
![Step 8 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/b249579a-33af-4733-9119-c45a5be49430/c79dde21-952a-4154-b53a-202981b1e7da.png)

### 9. Evaluate CCD cost
![Step 9 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/9ef83e54-fd18-4fad-97e6-7a3dcae5aec0/c9389f84-cab1-452c-acda-ad35a7282f00.png)

### 10. Click on Submit
![Step 10 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/ef2dbef9-4c2b-406c-9f9b-af54d5b41d7b/d9ecd212-a3c6-4bfa-ae53-871d7fbc5cea.png)

### 11. Click on Check
Enter the job list page and click the check button.
![Step 11 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/7d1f1187-7309-46ac-9b1e-8950594bf1c8/a0fc6a4f-1821-4123-98ea-7ef4fb93be92.png)

### 12. View the output files
View the generated files during inference.
![Step 12 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/22b6373a-0f87-4e5b-ab9e-5fe43b1ca979/7ccb3ea9-fe02-495f-ae4e-f8f910842db2.png)

### 13. Download logs
You can download the generated logs during inference.
![Step 13 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/5c84b7da-9675-4c59-ab8f-6538a9be4daf/224fb295-848d-436d-9abd-48d996b964b0.png)

### 14. Download result files
Download the output result files.
![Step 14 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/7b03340b-9002-4f1f-aedd-a1f23a147d43/ba001717-b755-47e7-a02a-48669d9c77b7.png)

### 15. Launch a JupyterLab
Launch a JupyterLab.
![Step 15 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/d30bc025-e87c-4f6b-b0a4-bb50a8f00de9/25ee7414-dd71-4218-93a1-5dd5fc46cad2.png)
After opening the jupyterLab page, you can write and run python code to view the inference results.
![Step 14 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/66bf8635-9d44-40ff-8880-3c9b1c82af6c/2e1f653b-d6e1-4c66-aab0-c2a999404d73.png)

### 16. Stop Job
During the inference run, you can stop the task at any time by clicking "Stop Job".
![Step 16 screenshot](https://images.tango.us/workflows/c87cb9e5-3e67-4730-b0db-f998fd6e3c3f/steps/99d8ced0-a39b-4916-94fd-ed80966e576b/a4634811-a58c-415f-b24c-c06d07d40892.png)