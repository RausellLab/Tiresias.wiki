### 1. Visualize AUC results for the cumulative distribution curves in MLflow:  

Connect to MLflow:  
`mlflow ui -p 5000`  
Open internet browser on the following address:http://localhost:5000/  

First MLflow window opening shows the models run:

![1_Train_scshot](https://user-images.githubusercontent.com/47349952/72817780-aaebc700-3c6a-11ea-8502-8a52b30d4c65.png)

To visualize the cumulative distribution curve, select the relevant models and click on _compare_:

![2_Train_selection_scshot](https://user-images.githubusercontent.com/47349952/72817796-b0491180-3c6a-11ea-85f8-99f67ac094e8.png)

On the bottom left of the opening page, click on _cum_dist_: 

![3_Train_cum_distr_scshot](https://user-images.githubusercontent.com/47349952/72817797-b0491180-3c6a-11ea-87fd-7e06d1d172a6.png)

Click on _step_ from the choices on the left for a visualization of all protein coding genes on the x axis:

![4_Train_download_scshot](https://user-images.githubusercontent.com/47349952/72817798-b0491180-3c6a-11ea-8db9-fe44b4b73d9f.png)

Plots can be downloaded, and more information is revealed by placing the pointer on the curves, such as the percentage of known disease genes found in the first 16 predictions:

![5_Test_scshot](https://user-images.githubusercontent.com/47349952/72817800-b0491180-3c6a-11ea-970c-2b0bcaead98f.png)

## All results can be found in the /reports folder:

![6_Prediction_results](https://user-images.githubusercontent.com/47349952/72817801-b0e1a800-3c6a-11ea-828a-857fadcd95d1.png)

### 2. Model performances and parameters:  
Model performances based on the AUC of the cumulative curve, with all the run parameters per model can be found in files “_loocv_best-runs-by-model_” for LOOCV results and in files “_test_best-runs-by-model_” for the test run results.

### 3. Gene rankings:  
Ranking results of the LOOCV of the unlabeled genes can be found in the file “_predictions_”.

![7_Prediction_rankings](https://user-images.githubusercontent.com/47349952/72817803-b0e1a800-3c6a-11ea-93e7-47ffe9419115.png)

The predictions of each model on each node is presented in a heatmap:

![9_heatmap](https://user-images.githubusercontent.com/47349952/72817991-0322c900-3c6b-11ea-926c-190c120a799c.png)

### 4. Statistical comparisons:  
Results for the statistical pairwise metrics can be found in figure format in the files “_loocv_best-runs-by-model_pairplot.png_” or “_test_best-runs-by-model_pairplot.png_”. 

![8_spearmans](https://user-images.githubusercontent.com/47349952/72817989-028a3280-3c6b-11ea-93f2-9db7b84c2891.png)
