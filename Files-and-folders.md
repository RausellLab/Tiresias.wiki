## List of pipeline folders
`data`: 	
* input networks in [_edge_lists/_](../blob/master/data/edge_lists/)  
* optional extra node features (_node_attributes_)  
* labeled GRCh37 Ensembl gene IDs protein coding genes based on the disease gene list (_train_node_labels_)  
* labeled GRCh37 Ensembl gene IDs protein coding genes based on the test set gene list (_test_node_labels_)

`parameters`:	parametrization of the models.

`src`:	core code of _Tiresias_. Includes all models, bagging, LOOCV, _artifacts_ folder creation (intermediate files), _mlruns_ visualization folder creation (AUC of the cumulative distribution curve, ranking of unlabeled nodes, assessment metrics such as Spearman’s coefficient). 

## List of pipeline files
[`README`](../blob/master/README.md): 	instructions for _Tiresias_ installation and use.

[`config.yml`](../blob/master/config.yml): 	file to be user-updated with the relevant system resources, input files paths, and the methods selection.

[`Makefile`](../blob/master/Makefile): 	all available steps of the run, the pipeline of _Tiresias_.

[`environment.yml`](../blob/master/environment.yml): 	dependencies of the run.

[`data/node_attributes`](../blob/master/data/node_attributes.tsv): 	optional extra node features file- already provided or user-provided.

[`data/train_node_labels`](../blob/master/data/train_node_labels.tsv): file with all protein coding genes and their corresponding label according to the disease gene list of interest. A file with 1 column: _node_ which is the GRCh37 Ensembl gene IDs of the disease genes of the disease of interest.  

[`data/test_node_labels`](../blob/master/data/test_node_labels.tsv): file similar to the above (_train_node_labels_) but for testing the generalisation of the trained models.  

[`data/edge_lists/layer*.tsv`](../blob/master/data/edge_lists/layer_0.tsv): 	network examples. Each network is in a tab-delimited file with 3 columns: src, dst, weight. Unweighted networks need to be weighted (1 as weight of each edge).
[`parameters/features`](../blob/master/parameters/features.json):	file with random walks and skip gram (embeddings) parameters.

[`parameters/models_validation`](../blob/master/parameters/models_validation.json):	file with all model parameters for the runs of the validation step of the pipeline; the run on the disease gene list.  

[`parameters/models_test`](../blob/master/parameters/models_test.json):	file with all model parameters for the runs for the optional test step of the pipeline; the run on the test set gene list.  

## List of model configurations  
  
| Model name                      | Description                                                                 |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `direct neighbors`                      | label propagation method- no learning                                                                 |
| `label_spreading`                             | label propagation method- no learning                                                                 |
| `rwr`                                         | random walk with restart- no learning                                                                 |
| `rwr_m`                                       | random walk with restart for multilayer networks- no learning                                         |
| `bagging_logistic_regression`                 | node2vec (embeddings) coupled with logistic regression                                                |
| `bagging_logistic_regression_with_attributes` | node2vec (embeddings) coupled with logistic regression for learning, with extra gene features         |
| `bagging_mlp`                                 | node2vec (embeddings) coupled with multilayer perceptron (MLP) for learning                           |
| `bagging_mlp_with_attributes`                 | node2vec (embeddings) coupled with multilayer perceptron (MLP) for learning, with extra gene features |
| `bagging_gcn`                                 | graph convolutional networks                                                                          |
| `bagging_gcn_with_attributes`                 | graph convolutional networks, with extra gene features                                                |
| `bagging_rgcn`                                | relational graph convolutional networks for weighted networks                                         |
| `bagging_rgcn_with_attributes`                | relational graph convolutional networks for weighted networks, with extra gene features               |
