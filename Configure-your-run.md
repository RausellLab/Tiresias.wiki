## 1) Edit the configuration file _config.yml_ with:  
   a. Number of CPUs, GPUs, and memory in GB available to run the tool.  
   b. Your input data with the absolute or relative path to the files below:    
  - edge lists: networks  
  - node attributes: extra gene features  
  - train_node_labels: labeled protein coding gene list  
  - test_node_labels _(optional)_: same as above with labels from the test set  
   c. Your choice of models to run: _True_, for running _False_, for dropping

## 2) If needed, edit the _Makefile_: 
In order to use part of the provided pipeline, remove the part you do not want to use from the last line. 
For example, if you have already run the data preparation step: 

```bash
`.PHONY: pipeline`
`pipeline:       ## Run the whole pipeline.`
        `$(MAKE) data random-walks embeddings validation test predict`
````
becomes
```bash
`.PHONY: pipeline`
`pipeline:       ## Run the whole pipeline.`
        `$(MAKE) random-walks embeddings validation test predict`
````

## 3) Hyperparameters search
Hyperparameters can be customized for each model by modifying the _features.json_, _models_validation.json_, _models_test.json_, in the /_parameters_ folder. Models can be optimized based on the available computational resources in terms of run time and based on each targeted disease. The size of the search space depends on the computational and time resources of the user. 
