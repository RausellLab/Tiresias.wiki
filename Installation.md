## Install & run test

Create your _Tiresias_ directory:  
`mkdir Tiresias`

Clone the git repository:  
`git clone https://github.com/RausellLab/tiresias`  
or  
`git clone git@github.com:RausellLab/Tiresias.git`  

Enter the git directory:  
`cd Tiresias/`

Setup your conda environment and activate it:  
`conda env create -f environment.yml && conda activate tiresias`

Pull node2vec docker image:  
`make node2vec-image`

If docker is not found, try first to run:  
`python3 -m pip install --user docker`

Run test with the dummy data provided to make sure Tiresias is ready to use:  
`make pipeline`

See the results (with MLFlow: https://mlflow.org/):  
`mlflow ui`  
Go to **http://localhost:5000/** in your web browser.


After having installed the _conda_ and _docker_ dependencies and cloned the _Tiresias_ git package as presented in the [README](../blob/master/README.md) file, and before running it for your disease gene list of interest, check the [Guidelines](https://github.com/RausellLab/Tiresias/wiki/Before-launching-tiresias) below and/or the longer ones following for a more comprehensive understanding of each step.
