## 1) Edit the configuration file _config.yml_ with:  
   a. Number of CPUs, GPUs, and memory in GB available to run the tool.  
   b. Your input data with the absolute or relative path to the files below:    
  - edge lists: networks  
  - node attributes: extra gene features  
  - train_node_labels: labeled protein coding gene list  
  - test_node_labels: OPTIONAL, same as above with labels from the test set. If no test_node_labels file is indicated it will take a random sample from the train_node_labels file.
  -test_fraction: fraction of samples from train_node_labels taken to generate the test_node_labels is such is not indicated.float from 0 to 1.  

c. Your choice of models to run: _True_, for enabling _False_, for disabling.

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
`pipeline:       ## Run the whole pipeline minus the data preparation.`
        `$(MAKE) random-walks embeddings validation test predict`
````

## 3) Hyperparameters search
Hyperparameters can be customized for each model by modifying the [_features.json_](../blob/master/parameters/features.json), [_models_validation.json_](../blob/master/parameters/models_validation.json), [_models_test.json_](../blob/master/parameters/models_test.json), in the [_parameters_](../blob/master/parameters) folder. Models can be optimized based on the available computational resources in terms of run time and based on each targeted disease. The size of the search space depends on the computational and time resources of the user. 