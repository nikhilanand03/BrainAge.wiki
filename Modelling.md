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

## Random Forest Regressor (adding noise to labels) and Linear Correction

1. To access the code, go to the filepath 'model_for_connectivity/modelling_RF.ipynb'.

2. A noise with a standard deviation of 'sigma' was added to the age labels.

3. A grid search was performed using sigma and n_estimators (number of estimators in the Random Forest Regressor) as the variables. Results were plotted, the the optimum values were found at sigma = 1.5 and n_estimators = 100.

<img width="531" alt="image" src="https://github.com/nikhilanand03/BrainAge/assets/75153414/2f2eda91-84e3-488b-a8d0-3f5755805f23">

4. Based on the train data, the slope and intercept of the correlation between actual and predicted age was determined, and this was added as a bias to the test data, allowing for a small improvement in test MAE. (MAE = 8.64 years)

## Random Forest Regressor with Data Augmentation

1. To access the code, go to the filepath 'model_for_connectivity/modelling_aug_RF.ipynb'.

2. The data was first divided into train and test sets. Following this, a K-fold cross validation was carried out where the train set was divided into train and validation sets.

3. The final train set was augmented with extra data points by adding noise with a standard deviation of sigma to the features and labels.

4. Finally the augmented data was fit to the Random Forest Regressor and K-fold validation errors were obtained. Overall, an average validation error of 10 years was noted.

5. Different values of n_estimators, max_depth and min_samples_split parameters were tried to reduce overfitting, but with no success.

## Using alternate feature sets

The same model architecture was tried with alternate sets of features to test the performance on the model.

1. To access the code that uses the entire functional connectivity matrix as the feature set, go to the filepath 'model_conn_wo_centrality/modelling_wo_centrality.ipynb'.

2. To access the code that uses both the functional connectivity matrix and the amplitude domain and spectral domain features, go to the filepath 'model_other_features/model_conn_exports.ipynb'.

3. To access the code that uses only the amplitude domain and spectral domain features, go to the filepath 'model_other_features/model_no_conn.ipynb'.

4. A quick glance through the section "Random Forest Regressor with Data Augmentation" should clarify some key ideas about the model architecture used in all 3 codes.

5. Validation MAE settled at around 10 years for the 1st and 2nd code (not a marked improvement).

6. While using only amplitude and spectral domain features, results were fairly good over multiple runs, with an MAE of 7 years.