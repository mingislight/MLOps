# Diabetes Prediction MLOps with Azure Machine Learning
 
This is my first time deploying a machine learning model on the cloud. It is a hands-on learning project from my Microsoft machine learning engineering (MLE) studies. It trains a model that predicts diabetes, and it uses GitHub Actions to move the work from dev to prod to deployment.
 
It is based on Microsoft's [mslearn-mlops](https://github.com/MicrosoftLearning/mslearn-mlops) lab. Microsoft wrote the original code and lab instructions. My changes are listed below.
 
> This project is for learning only. Do not use it for medical decisions.
 
## How it works
 
```mermaid
flowchart LR
    A[Open a pull request] --> B[Train on dev data]
    B --> C{Review scores}
    C -->|/train-prod| D[Train on prod data]
    D --> E{Review scores}
    E -->|/deploy-prod| F[Deploy to an online endpoint]
```
 
| Step | Trigger | What happens |
|---|---|---|
| Dev | Open a pull request that changes the training code | Trains on dev data and posts the scores on the pull request |
| Prod | Comment `/train-prod` | Trains on prod data and posts the scores |
| Deploy | Comment `/deploy-prod` | Deploys a model to a real-time endpoint |
 
A person reviews the scores before each next step.
 
## The model
 
- **Type:** Logistic regression (scikit-learn)
- **Input:** Pregnancies, plasma glucose, diastolic blood pressure, triceps thickness, serum insulin, BMI, diabetes pedigree, and age
- **Output:** `0` (not diabetic) or `1` (diabetic)
- **Data split:** 7,000 records for training and 3,000 for testing
 
The model is simple on purpose. The main goal of this project is to practice MLOps: how to train, review, deploy, and retrain a model in a repeatable way.
 
## Results
 
| Environment | Regularization rate | Accuracy | AUC |
|---|---|---|---|
| Dev | 0.1 | 0.774 | 0.848 |
| Prod | 0.1 | 0.774 | 0.848 |
| Dev (retrain) | 1 | 0.773 | 0.848 |
| Prod (retrain) | 1 | 0.773 | 0.848 |
 
- **Accuracy:** The model was right about 77 times out of 100 on the test data.
- **AUC:** Given one diabetic and one non-diabetic patient at random, the model gives the diabetic patient the higher risk score about 85% of the time.
 
Dev and prod scores match because the lab's two datasets give the same results. This confirms that the pipeline works, not that the model performs well on new data.
 
Retraining with a higher regularization rate scored slightly lower, so 0.1 is the better setting.
 
### Endpoint test
 
I sent two made-up patients to the live endpoint:
 
| Patient | Glucose | BMI | Age | Prediction |
|---|---|---|---|---|
| 1 | 104 | 27.37 | 43 | `1` (likely diabetic) |
| 2 | 85 | 22.5 | 23 | `0` (likely not diabetic) |
 
The endpoint is not kept running, because it costs money for as long as it is deployed.
 
## Progress
 
- [x] Create the Azure Machine Learning workspace and data assets
- [x] Connect GitHub Actions to Azure
- [x] Train in dev from a pull request
- [x] Train in prod from a pull request comment
- [x] Deploy to an online endpoint and test it
- [x] Retrain through a second pull request
 
## What I changed
 
- **Training job:** Set `src/job.yml` to use the dev data asset, and changed the regularization rate from 0.01 to 0.1.
- **Automatic dev training:** Added a pull request trigger to `train-dev.yml`.
- **Deployment size:** Used `Standard_D2ads_v5`, because my subscription had no quota for the lab's default size.
 
## What I learned
 
- **Check quota first.** My compute failed because the lab's default VM family had a limit of 0. I fixed it by choosing a family that had quota.
- **Deployment takes patience.** The endpoint took more than 15 minutes to deploy. It looked stuck, but it was still working.
- **Push work to GitHub often.** My cloud session restarted and cleared my files, but my code was safe on GitHub.
- **Job settings override script defaults.** `job.yml` passes its own `reg_rate`, so changing only the default in the Python script has no effect.
- **Matching scores need a second look.** Dev and prod scores were identical, which would be a warning sign with real data. Here it comes from the lab's datasets.
- **Keep secrets out of code.** The Azure credentials are stored as GitHub environment secrets.
- **Training and deployment are separate here.** The lab deploys the ready-made model in the `model` folder, not the model from the latest training run. A real project should register the trained model and deploy that version.
 
## Project structure
 
| Path | Purpose |
|---|---|
| `.github/workflows/` | Dev training, prod training, and deployment workflows |
| `src/` | Training script, job settings, and deployment script |
| `model/` | Ready-made MLflow model used for deployment |
| `experimentation/` | Notebooks and dev data |
| `production/` | Prod data |
| `infra/` | Azure setup scripts |
| `docs/` | Microsoft's lab instructions |
 
## Run it yourself
 
You need an Azure subscription, a GitHub account, and vCPU quota for the VM sizes you choose.
 
1. Create the Azure resources with `infra/setup.sh`. Check your quota first and change the VM sizes if needed.
2. Create the `diabetes-dev-folder` and `diabetes-prod-folder` data assets, as shown in `docs/07-deploy-monitor.md`.
3. Create `dev` and `prod` environments in GitHub.
4. Add a service principal's JSON to both environments as a secret named `AZURE_CREDENTIALS`. Never commit this value.
5. Open a pull request that changes `src/job.yml` or `src/train-model-parameters.py`.
6. Review the scores, then comment `/train-prod` and `/deploy-prod`.
 
**Cost warning:** The online endpoint is billed for as long as it is deployed. Delete the endpoint or the resource group when you finish.
 
## Tools
 
Azure Machine Learning, GitHub Actions, Azure CLI, Python, scikit-learn, and MLflow
 
