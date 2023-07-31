Multiple approaches were followed for modelling before arriving at a stable model.

## Support Vector Regressor and PCA

A Support Vector Regressor was developed in an attempt to train on the functional connectivity matrix data extracted from the first 150 preprocessed subjects.

1. To access the code, go to the filepath 'model_for_connectivity/modelling_SVR.ipynb'.

2. The features were imported from 'fconn_feature_script.py', which exported features corresponding to graph centrality measures extracted from the functional connectivity matrices of all 150 subjects. 1530 features were observed for each subject.

3. After running a PCA, 200 features were retained that had the maximum variance between subjects.

4. The age labels were imported and after data cleaning, the size of the dataset reduced to about 118 subjects.

5. Labels were augmented with a normal random variable with standard deviation 1 and mean 0, and the augmented labels along with the corresponding features were inputted into the dataset.

6. The data and the labels were then fit to the SVR model and an MAE of 9.57, R^2 of 0.064 and Pearson correlation of 0.508 between the predicted and actual age were observed.

7. Linear corrections were attempted to transform the correlation plot to the origin and results were barely satisfying. Though error was large, a general upward trend was observed when the actual age went higher.

<img width="571" alt="image" src="https://github.com/nikhilanand03/BrainAge/assets/75153414/96a1dcff-0eef-4d4a-829f-922b6828f738">

## Random Forest Regressor

Given that PCA does not take into consideration the labels before eliminating features, a Random Forest Regressor was attempted to judge the best features out of the connectivity features.

1. To access the code, go to the filepath 'model_for_connectivity/modelling_RF.ipynb'.

2. The entire dataset along with the labels (118 subjects) were imported and fed into a Random Forest Regressor made up of 100 estimators.

3. The feature importances were plotted as:

<img width="348" alt="image" src="https://github.com/nikhilanand03/BrainAge/assets/75153414/1cd8dafe-6fe1-4be4-a6e8-c6164a98f67c">

4. Finally, results were computed on the train data:

<img width="248" alt="image" src="https://github.com/nikhilanand03/BrainAge/assets/75153414/9cab6d1a-6685-474c-ada7-4a41defa1532">

These results show us that the model has been able to generate an accurate function that maps the features to the labels.

5. Results computed on the test data were not as promising:

<img width="250" alt="image" src="https://github.com/nikhilanand03/BrainAge/assets/75153414/8020cc97-55a5-4dfc-ae19-c05145e63a74">

This shows that there is some amount of overfitting done by the model to the training data, reducing the generalisability of the model.



