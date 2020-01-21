
### 1) Activate your conda environment from inside your _Tiresias_ repository:  
`conda activate tiresias`
### 2) Activate node2vec docker container if you want to launch node2vec as a model:  
`make node2vec-image  `
### 3) Run the _Tiresias_ pipeline:  
`make pipeline`  
or run steps separately if you wish:  
`make data`  
`make random-walks`  
`make embeddings`  
`make validation`  
`make test`  
`make predict`  