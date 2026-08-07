# Dataset Complexity in Joint and Continual Traning

In the context of vision based classification tasks, the complexity of a model is dependent on the distance and overlap between the category distributions. An additional challenge is introduced when combining datasets and training them jointly and continually. Different combination methods yield different performances and this study aims to determine the complexity of a dataset and its effect on the different combination in terms of model development.

## config

pip install pytorch and avalanche. Use jupyter notebook

## files

unzip the MNIST dataset files

For the joint training  experiment run mpMNISTcontaminated.ipynb

For continual training experiment with contaminated data run mpCONTINUAL.ipynb

For testing diferent continual strategies mpCONTINUAL-MethodTest.ipynb

logs after running the tests are in folders
ContinualContaminatedLogs/
ContinualMethodLogs/

Values from the logs are manualy extracted and encoded into plots.ipynb

## datasets

I have only included the clean MNIST and 25% intra overlap dataset. Expermiment needs 9 others, different schemes inter and intra and different overlap 25,50,75,and100%. Message me if you want those as well. But the Two datasets are enough to run enough cells in the notebook to see the general result. Other cells are very similar, only uses different dataset and generates different result
