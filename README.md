# HCDR (Home Credit Default Risk)

## Project Description
Many people struggle to get loans due to insufficient or non-existent credit histories. Home Credit,
a non-banking financial institution, operates in 14 countries (including the United States, Russia,
Kazahstan, Belarus, China, and India) and is looking to provide lending to these indviduals. In
order to be more accomodating and ensure a positive loan experience, they utilize a variety of
alternative data (like teclo and transactional information) in order to predict if a client will have
difficulties in repaying.

## ML Models Compared
Logistic Regression, Random Forest, SGDClassifier, XGBClassifier, and neural network model

## Evaluation Metric
 * Accuracy (accuracy_score) - measures how many observations were correctly classified over the total number of observations.
 * AUROC (roc_auc_score) - Area Under the Receiver Operating Characteristic Curve; provides probablities for binary classification.

## Reflection
The initial hypothesis that the neural network would provide a significant improvement in
our Kaggle scores over the leading model from Phase 2, the hyperparameter-tuned XGBClassifierwas proven incorrect. 
The accuracy scores acrossed all models were close to 92%, but the AUROC scores were more insightful.
The neural network performed well, with a private Kaggle score of 0.75347 and a public Kaggle score of 0.75381.
However, the hyperparameter-tuned XGBClassifier model from Phase 2 outperformed the neural network, generating a private score of
0.76872 and public score of 0.77088. Further feature engineering could yield improvement in the neural network and may outperform
the XGBClassifier model. The future of the project lies in expanding feature engineering and exploring
ensembles of multiple of our current or new models in order to achieve higher AUROC
scores on the Kaggle competition.

