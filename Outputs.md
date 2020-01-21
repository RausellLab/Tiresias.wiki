### 1. Visualize AUC results for the cumulative distribution curves in MLflow:  

Connect to MLflow:  
`mlflow ui -p 5000`  
Open internet browser on the following address:http://localhost:5000/  
### 2. Model performances and parameters:  
Model performances based on the AUC of the cumulative curve, with all the run parameters per model can be found in files “loocv_best-runs-by-model” for LOOCV results and in files “test_best-runs-by-model” for the test run results, in directory: /reports

### 3. Gene rankings:  
Ranking results of the LOOCV of the unlabeled genes can be found in the file “predictions” in directory: /reports

### 4. Statistical comparisons:  
Results for the statistical pairwise metrics can be found in figure format in the files “loocv_best-runs-by-model_pairplot.png” or “test_best-runs-by-model_pairplot.png” in directory: /reports