# Applying supervised learning to predict student dropout 


## 1. Introduction  
Student dropout is a significant challenge in higher education, particularly for 
international pathway providers such as Study Group, as early withdrawal disrupts 
academic progress, reduces institutional revenue, and affects student well-being. 
Research highlights that dropout arises from multiple interacting factors, 
including academic preparedness, engagement, assessment performance, 
language proficiency, and cultural adjustment (Tinto, 1993; Yorke & Longden, 
2004). International students face additional barriers such as linguistic challenges 
and acculturation stress, reinforcing the need for early, data-informed 
interventions. Recent studies demonstrate that machine learning can effectively 
predict student persistence, with ensemble models like XGBoost excelling in 
handling complex educational data (Huang & Fang, 2013). Building on these 
insights, this project applies XGBoost and Neural Network algorithms to three 
progressively enhanced datasets from the Study Group to develop an accurate 
and interpretable student dropout prediction model, enabling earlier 
identification of at-risk learners and supporting targeted retention strategies. 

## 2. Dataset 
The study used data from 25,060 students across multiple international study 
centres provided by Study Group. Three progressively enhanced datasets were 
developed. Stage 1 (16 features) included demographic, academic, and enrolment 
details forming the baseline for dropout prediction. Stage 2 (18 features) added 
attendance-related variables to capture learner engagement and absence 
behaviour. Stage 3 (21 features) incorporated academic performance indicators 
such as assessed, passed, and failed modules, providing deeper insight into 
student achievement. These datasets were used to build and evaluate machine 
learning models for predicting student dropout risk.  

## 3. Methods  
Background of the two models used in the dropout prediction study Table: Background of machine learning models

![Screenshot](Background_of_machine_earning_models.png)


## 3.1  Description of the Methodologies Used for Analysis 
This study used a supervised machine learning approach to predict student 
dropout risk based on demographic, behavioural, and academic performance 
data. Two models were developed and compared. XGBoost and a Neural 
Network to identify the most effective algorithm for early dropout prediction. 
Data preparation involved cleaning, handling missing values, encoding 
categorical variables, and normalising numerical features. The dataset was 
divided into training (80%) and testing (20%) subsets. Progressive feature 
engineering was applied across three dataset stages. Each model was trained 
both without and with hyperparameter tuning to optimise performance. Model 
evaluation used Accuracy, Precision, Recall, AUC, and confusion matrices to 
assess predictive capability. 

## 4. Experiments and Results  
## 4.1 Stage 1 datasets analysis 
## 6.1.1 Target variable observation 
The target variable CompletedCourse represents whether a student completed their course (1) or dropped out (0). Figure indicates class imbalance. 

![Screenshot](Target_bar_plot.png)
## 6.1.2 XGBOOST and Neural Network training results stage 1 
All models in Table Model performance stage 1  achieved around 89% accuracy, with only minor variations 
after tuning. XGBoost consistently showed stronger class separation (higher AUC) 
than the Neural Network. The Neural Network had comparable precision and recall, but a notably lower AUC, suggesting less confident probability outputs. Hyperparameter tuning produced only marginal gains, improving AUC and precision slightly, but with small trade-offs in recall. Both models still show bias toward the majority class (Class 1) and would benefit from class balancing or threshold optimisation in later stages. 
![Screenshot]( Model_performance_stage_1.png)

## 4.2. Stage 2 datasets analysis  
## 4.2.1 Imputation histogram stage 2
The histogram plot Figure Histograms of missing values, stage 2 indicates skewed data; therefore, the median is a more appropriate measure for handling skewed data for imputation.
![Screenshot]( Histograms_of_missing_values_stage_2.png)

## 4.2.2 XGBOOST and Neural Network training results stage 2 
The XGBoost achieved the highest accuracy (≈90.6%) and AUC (≈0.91), showing excellent predictive strength for dropout detection. The Neural Network 
improved meaningfully with tuning, especially in reducing false negatives and 
enhancing recall. The confusion matrices indicate that both models accurately detect most non-dropouts (Class 1) but still struggle slightly with the minority dropout class (Class 0).  Overall, the inclusion of attendance features in Stage 2 strengthened both models, with XGBoost outperforming Neural Network in generalisation and consistency Table: Model Performance stage 2. 
![Screenshot]( Model_Performance_stage_2.png)

## 4.3 Stage 3 datasets analysis 
## 4.3.1 Imputation histogram stage 3 
The histogram plot in Figure indicates that 
FailedModules, AuthorisedAbsenceCount, and UnauthorisedAbsenceCount are skewed; therefore, the median is a more appropriate measure for handling skewed data for imputation. In contrast, the histogram plots for PassedModules and 
AssessedModules display a normal distribution, suggesting that the mean is suitable for imputing their missing values. 
![Screenshot]( Histograms_missing_values_stage_3.png)

## 4.3.2 Features importance stage 3 
The feature importance plot shows that PassedModules is by far the most influential variable, followed by AssessedModules CentreName_ISC_Kingston and CentreName_ISC_RHUL. Other features play only minor contextual roles. 
This dominance of outcome-related features explains the jump in model performance in Stage 3, Figure: Feature importance stage 3.
![Screenshot]( Feature_importance_stage_3.png)

## 4.3.3 XGBOOST and Neural Network training results stage 3 

The XGBoost achieved near-perfect performance on the Stage 3 dataset 
(Accuracy ≈ 99%, AUC ≈ 0.999), with minimal effect from hyperparameter tuning due to model saturation. The Neural Network showed a substantial improvement after tuning, with accuracy rising to ≈97% and AUC to 0.93, reflecting stronger discrimination between dropouts and completers. The confusion matrices demonstrate that both models now predict almost all students correctly. Overall, both models exhibit exceptional capability in predicting student dropout, with XGBoost maintaining a slight edge in precision and AUC Table: Model Performance stage 3
![Screenshot]( Model_Performance_stage_3.png)

## 4.4 Comparative Analysis: Stage 1 vs Stage 2 vs Stage 3 
Model performance improved progressively from Stage 1 to Stage 3 as new and 
more informative features were introduced. 
- Stage 1 achieved moderate accuracy (~89%) and AUC (~0.87–0.88), as the 
models relied mainly on information with limited predictive value.
- Stage 2 accuracy rose to ~90%, and AUC exceeded 0.91 for XGBoost, showing that behavioural engagement strongly correlates with dropout 
risk.
-  Stage 3 (added academic performance features) produced a dramatic leap 
in performance. XGBoost reached ≈99% accuracy and AUC ≈ 0.999, while 
the tuned Neural Network achieved ≈97% accuracy and AUC ≈ 0.93.
Overall, the results show that feature enrichment had a far greater impact on 
model prediction. 

## 5  Conclusion 
This study showed that machine learning models, particularly XGBoost and 
Neural Networks, can effectively predict student dropout risk. Model performance improved across stages as more meaningful features were 
added, with Stage 3 achieving near-perfect accuracy. However, the dataset’s 
class imbalance and potential data leakage from outcome-related features may overestimate performance. Future work should involve larger, more diverse datasets for model generalisation, fairness, and transparency in 
identifying at-risk students.  

## 7   References 
Tinto, V. (1993) Leaving College: Rethinking the Causes and Cures of Student 
Attrition. 2nd edn. Chicago: University of Chicago Press.

Huang, S. and Fang, N. (2013) ‘Predicting student academic performance in an 
engineering dynamics course: Machine learning vs. statistical methods’, 
Computers & Education, 61, pp. 133–145. 