# Project Proposal

## Your Information

**Project Title:** Finding Optimal Crops Given Soil Details to Improve Yield

---

## 1. Introduction/Background

**Dataset:** Crop Recommendation  

**Dataset Link:** https://drive.google.com/file/d/1twUA9pGCkRokCnfFYJmkw3SosHQRcxoT/view?usp=sharing  

**Dataset Description:** This dataset contains 2,200 instances with 7 features: nitrogen (N), phosphorus (P), potassium (K), temperature, humidity, pH, and rainfall. The target variable is one of 22 crop types.

Maximizing yield is vital for food security, but farmers often rely on tradition rather than soil-specific data. Machine learning can analyze soil and climate conditions to recommend crops that maximize yield, reduce waste, and promote sustainability. Data-driven farming aligns inputs with crop needs, improving productivity while minimizing environmental costs (Afzal, 2025).

**Literature Review:** 
1. Afzal et al. (2025) – Incorporating Soil Information with Machine Learning for Crop Recommendation to Improve Agricultural Output  

Proposed RFXG (Random Forest + XGBoost) for crop recommendations, achieving 98% accuracy using soil and climate parameters.

2. Vhatkar et al. (2025) – Enhancing Prediction of Crop Yield and Soil Quality Classification Using Machine Learning

Applied IP-EF feature selection for crop yield and soil quality prediction, showing improved accuracy through iterative data partitioning.

3. Elbasi et al. (2023) – Crop Prediction Model Using Machine Learning Algorithms

Compared ANNs, SVMs, and Random Forests, highlighting machine learning’s ability to use historical and real-time soil/weather data for accurate predictions.

---

## 2. Problem Definition
Farmers often select crops without data-driven guidance, leading to:

1. Suboptimal yields when soil nutrients, pH, or moisture are mismatched.

2. Inefficient resource use, with wasted water and fertilizer.

3. Greater risk under climate variability, as traditional methods can’t adapt quickly.

I aim to answer: Which crop will perform best under given soil and climate conditions? By providing tailored recommendations, the system can increase yield, reduce costs, and support smallholder farmers with more stable incomes and food security.

---

## 3. Methods

### Data Preprocessing Methods
1. **Z-Score Standardization:** Z-score standardization to normalize feature ranges. <br>
I plotted the feature ranges for all seven input variables (N, P, K, temperature, humidity, pH, and rainfall) using the dataset's descriptive statistics. Through visual inspection of the feature distributions and ranges (min, max, quartiles), I determined that no extreme outliers were present that would require removal. All values fell within reasonable agricultural ranges for soil and climate conditions.
<p align="center">
  <img src="./assets/k_distribution.png" alt="K-distribution" width="45%">
  <img src="./assets/n_distribution.png" alt="N-distribution" width="45%">
  <img src="./assets/p_distribution.png" alt="P-distribution" width="45%">
  <img src="./assets/covariance_matrix.png" alt="Covariance-Matrix" width="45%">
</p>
2. **Principal Component Analysis (PCA):** I used a PCA prior to applying a multilayer perceptron to the data. This PCA compressed the data into 5 components that held the meaning of the original data. This helped reduce overfitting by removing extraneous and non-representative patterns that otherwise may have been learned by the MLP and by reducing the number of inputs (slightly) improving speed and complexity. 

### Machine Learning Algorithms/Models

**Supervised Learning Methods:**
I will use an ensemble of the following methods. 
1. **Logistic Regression:** 
I implemented multinomial logistic regression using scikit-learn's LogisticRegression with a maximum of 1000 iterations. The 
model was trained on the standardized features and evaluated using accuracy, precision, recall, and F1-score (both weighted 
and per-class) to assess its performance across all 22 crop categories. This approach serves as a robust linear baseline that 
captures the relationship between soil/climate conditions and optimal crop selection. 
   - **Architecture:** Multinomial logistic regression with softmax activation for 22-class classification
   - **Hyperparameters:** Maximum 1000 iterations, LBFGS solver, L2 regularization (default)
2. **Random Forest:** 
I used a Random Forest model to reduce overfitting and capture complex relationships in the data. With Random Forest, due to 
its ensemble nature, I can see individual errors and individual patterns be averaged out in favor of the true trends in data. 
   - **Architecture:** Ensemble of 100 decision trees with bootstrap sampling and random feature selection. I chose this to capture non-linear relationships and feature interactions that linear models cannot detect. Random Forest is ideal for agricultural data because it naturally handles mixed feature types and captures interactions between soil nutrients and climate conditions
   - **Hyperparameters:** 100 total trees, default max_depth (unlimited), and full dataset for each tree. 
3. **Neural Network:** 
A 2 layer neural network to capture more complex non-linear relationships in the data than a simple 
logistic regression model. I think that there may be certain non-linearities that require attention in the data, and for 
those cases, it is best to use a slightly more complex model. This is a 2-layer net with 10 hidden neurons, trained with a 
maximum iterations of 500, using ReLU as the activation and Adam as the optimizer. 
   - **Architecture:** Single hidden layer with 10 neurons, ReLU activation, softmax output layer
   - **Hyperparameters:** 1 hidden layer, 10 hidden neurons, 500 iterations, Adam optimizer with an initial learning rate of 1e-3, and weight decay coefficient of 1e-4.

These models will be implemented using PyTorch and scikit-learn.


---

## 4. Results and Discussion

### a) Project Goals and Expected Results

**Project Goals:**
- **Primary Goal:** Build a crop recommendation system with >95% accuracy and balanced F1-scores.
- **Secondary Goals:** 
  - Identify top 3–5 most important features.
  - Provide interpretable results for farmer trust.
  - Compare at least three algorithms for deployment readiness.
- **Sustainability Considerations:** Recommending crops aligned with soil conditions minimizes fertilizer, water, and input waste.
- **Ethical Considerations:** Avoid bias toward cash crops, ensure transparency, and keep the tool accessible to small-scale farmers.

**Evaluation Metrics:**
I selected accuracy, precision, recall, and F1-score as my evaluation metrics because they are appropriate for multi-class classification problems with balanced datasets. Accuracy provides overall performance, while precision and recall measure the model's ability to correctly identify each crop type without bias toward false positives or false negatives. F1-score balances precision and recall, which is crucial for crop recommendation where both missing the right crop and recommending the wrong crop have real-world consequences for farmers.

**Expected Results:**
Prior studies suggest ensemble models and neural networks will perform best with 97–99% accuracy (Vhatkar, 2025). Logistic regression should exceed 95%, while decision trees may be slightly lower but offer interpretability. Key predictors will likely be N-P-K ratios, rainfall, temperature, and pH. I anticipate confusion between crops with similar requirements (e.g., legumes). Feature masking will show which soil/climate factors are essential for prediction.

### b) Quantitative Metrics and Observed Results
I evaluated my three supervised models using the following metrics: 
accuracy, precision, recall, and F1-score. All models used the same 
preprocessing pipeline as well as an 80/20 train-test split and feature 
normalization. For the neural network, I applied PCA to reduce the 
input features to 5 components with 87.58% of explained variance to help prevent overfitting. I also 
performed stratified 5-fold cross-validation on all three models.

### Model Performance Summary

| Model | CV Accuracy (Mean ± Std) | Precision | Recall | F1-Score |
|-------|-------------------------|-----------|--------|----------|
| **Random Forest** | 0.9955 ± 0.0032 | 0.9956 | 0.9955 | 0.9955 |
| **Logistic Regression** | 0.9714 ± 0.0018 | 0.9718 | 0.9714 | 0.9713 |
| **Neural Network** | 0.9386 ± 0.0050 | 0.9392 | 0.9386 | 0.9385 |

### Model Performance Analysis

**1. Logistic Regression:**
On the 5-fold cross validation, my multi-class logistic regression model achieved a mean accuracy of 0.9714 with a standard deviation of 0.0018. I had a precision of 0.9718, a recall of 0.9714, and an F1-score of 0.9713.

These results show that the logistic regression model performs well on the dataset, and is able to predict the crop type with a high degree of accuracy, even with the class imbalance in my dataset. This suggests a large degree of linear trends in the data, as logistic regression performs well with such characteristics. However, the model struggled with certain crops like blackgram (F1: 0.94), rice (F1: 0.86), and jute (F1: 0.87), indicating limitations with certain classes, perhaps due to limited separability or less per-class data. For potential improvements, I may add squared or cubed terms to access more information about my data and certain higher order trends for single variables or create separability. 
This graph shows the importance of each feature: 
<p align="center">
  <img src="./assets/LR.png" width="45%">
</p>

**2. Random Forest:**
On the 5-fold cross validation, my random forest model achieved a mean accuracy of 0.9955 with a standard deviation of 0.0032. I had a precision of 0.9956, a recall of 0.9955, and an F1-score of 0.9955.

This model performed exceptionally well on my dataset (best out of the three), and maintains an extremely high degree of precision, recall and accuracy. This shows that the random forest is able to capture complex relationships while still generalizing well to the held-out test set. By preventing overfitting, random forest is able to grasp the likely complex trends in the data. The ensemble of 100 decision trees effectively captures feature interactions through bootstrap sampling and feature randomness. Only jute (F1: 0.96) and rice (F1: 0.96) showed slight imperfections, suggesting these crops may have overlapping soil and climate requirements. This is the 2-dimensional decision boundary created by the Random Forest using N and P:
<p align="center">
  <img src="./assets/RF.png" width="45%">
</p>
This is the  decision tree that the RF model generated:
<p align="center">
  <img src="./assets/RF_decision_tree.png" width="45%">
</p>

This achieved similar accuracy to the Naive Bayes model employed by (Elbasi et al., 2023), which utilized the same dataset as me. 

**3. Neural Network:**
I trained an MLP classifier with one hidden layer of 10 neurons, ReLU activation, and Adam optimizer for 500 iterations. I also applied PCA to reduce the input features to 5 components (explaining 87.58% variance) to help prevent overfitting.

On the 5-fold cross validation, my neural network model achieved a mean accuracy of 0.9386 with a standard deviation of 0.0050. I had a precision of 0.9392, a recall of 0.9386, and an F1-score of 0.9385.

This model performed worse than the logistic regression model and the random forest model, and I hypothesize that this is due to several factors. The neural network struggled with the same problematic crops as Logistic Regression (blackgram F1: 0.73, mungbean F1: 0.80, rice F1: 0.85, jute F1: 0.87). Since my simpler models perform better, perhaps the neural network is overcomplicating the relationships between features and is not able to generalize as well with the limited dataset size (2,200 samples across 22 classes). The convergence warnings during training suggest the model may need more iterations or better architecture. I think that using regularization techniques like L1 or L2, removing PCA preprocessing, or experimenting with different architectures would help improve performance. This graph displays the convergence and the loss per epoch. Overfitting is likely not the issue, as validation loss and training loss match very well. Overall, a different setup for the MLP may increase accuracy significantly, either by using weight decay, removing the PCA, or maybe using a deeper architecture.
<p align="center">
  <img src="./assets/Figure_1.png" width="45%">
</p>
### Model Comparison and Why Performance Differs

**Why Random Forest Performed Best:**
Random Forest excelled because it naturally handles the complex, non-linear relationships inherent in agricultural data. Crop selection depends on intricate interactions between soil nutrients (N-P-K ratios), climate conditions (temperature, humidity, rainfall), and pH levels. The ensemble approach captures these feature interactions through its tree-based structure while averaging out individual tree errors, resulting in robust predictions across all 22 crop classes.

**Why Logistic Regression Performed Well:**
The strong performance (97.14%) of Logistic Regression reveals that crop-soil relationships have a substantial linear component. Many crop recommendations can be approximated through linear combinations of soil and climate features. However, the 2.4% accuracy gap compared to Random Forest indicates that feature interactions are crucial for optimal performance, particularly for crops with complex requirements like legumes. Random Forest was better with crops that had fewer samples or more overlap with other crops. 

**Why Neural Network Underperformed:**
Several factors contributed to the Neural Network's poor performance: (1) **Data Size Limitation** - with only 2,200 samples across 22 classes, the network lacks sufficient data to learn complex patterns effectively; (2) **PCA Information Loss** - reducing 7 features to 5 components may have removed subtle but important information; (3) **Architecture Mismatch** - a single hidden layer with 10 neurons may be insufficient for complexity needed, but increasing size would worsen overfitting; (4) **Lack of Regularization** - without explicit L1/L2 regularization or dropout, the model struggles to generalize. Architecturally, the neural net was likely weak for this task, with the nonlinearities being insufficient to fit the data perfectly, and yet being nonlinear likely also harmed its ability to create linear separations. As the validation loss and training loss matched, the issue was not as simple as overfitting. 

**Consistent Problem Crops:**
Across all models, blackgram, mungbean, rice, and jute consistently underperformed, suggesting these crops have overlapping feature requirements or inherently complex relationships that are difficult to model. This pattern indicates that these crops may need additional features (soil texture, drainage) or domain-specific knowledge for improved predictions.

### Model Comparison and Insights

**Performance Ranking:**
1. **Random Forest (99.55%)** - Best overall, captures complex feature interactions
2. **Logistic Regression (97.14%)** - Strong linear baseline, interpretable
3. **Neural Network (93.86%)** - Underperforms due to architecture/data size mismatch
<p align="center">
  <img src="./assets/m1.png" width="100%">
 
</p>

<p align="center">
<img src="./assets/m2.png" width="100%">
</p>

**Further Details And Analysis:**
- Since precision, recall, and F1-score are all balanced for all models, I never struggle with identify or not identifying certain classes. Rather the issue is in mis-precisions across the board. It is not as if some classes are over-identified or under-identified during inference. 
- As seen in the confusion matrices, MLP and Logistic Regression struggle on similar class mismatches, although to different extents. This suggests a structural issue with the data that makes it harder to distinguish those classes for those models. Random Forest does not struggle with those classes as much, suggesting it can bypass those issues. 
- With any fold of the data in k-fold validation, I see relatively similar accuracy values. This means likely all the data is valuable, as the removal of any 20% of it has the same effect. 

**Key Findings:**
- **Model performances:** Random Forest achieved the highest accuracy (99.55%) by capturing complex feature interactions through its ensemble of 100 decision trees, while Logistic Regression's strong performance (97.14%) demonstrates that crop-soil relationships have a substantial linear component with interpretable coefficients. Neural networks underperformed (93.86%) due to small dataset size and PCA preprocessing that may have removed important information needed for effective training.
- **Certain crops consistently present classification challenges:** Blackgram (F1: 0.73), mungbean (F1: 0.80), rice (F1: 0.85-0.96), and jute (F1: 0.87-0.96) underperformed across all models due to overlapping requirements. These crops likely need additional domain-specific features or specialized modeling approaches to improve prediction accuracy.
- **Model selection depends on deployment priorities:** Random Forest is optimal for production accuracy while Logistic Regression excels in interpretability. The 2.4% accuracy gap between them represents the trade-off between maximum performance and explainable AI for farmer trust.

**Sustainability**
None of my models are excessively compute intensive, only taking minutes to train and milleseconds to conduct inference on standard CPUs. As far as emissions go, this project has had minimal impact. I do hope that the project can help food production worldwide, reducing global hunger and addressing climate change by making farming less energy and water intensive for newer crops. 

### Model Comparison Summary

| Model | Accuracy | Key Strength | Main Limitation | Best Use Case |
|-------|----------|--------------|-----------------|---------------|
| **Random Forest** | 99.55% | Captures complex interactions | Less interpretable | Production deployment |
| **Logistic Regression** | 97.14% | Highly interpretable | Limited to linear relationships | Baseline/explainable AI |
| **Neural Network** | 93.86% | Flexible architecture | Needs more data | Large datasets only |




### Next Steps

Future work should focus on feature importance analysis to identify critical soil/climate factors, addressing problematic crops (blackgram, mungbean, rice, jute) through additional features and domain expertise, and improving neural network performance with proper regularization and architecture changes. Deployment considerations include optimizing Random Forest for production and creating farmer-friendly interfaces for real-world application.

### Summary and Conclusions

My crop recommendation system successfully achieved all primary objectives, with Random Forest delivering the best performance (99.55% accuracy), followed by Logistic Regression (97.14%) and Neural Network (93.86%). The high accuracy across all models demonstrates that soil and climate features contain strong predictive signals for crop selection.


**Practical Impact:**
This system can help farmers make data-driven crop selection decisions, potentially improving yields while reducing resource waste and environmental impact. The balanced performance across 22 crop classes ensures reliable recommendations for diverse agricultural scenarios.

### Achievement of Project Goals
- **Primary Goal Achieved:** Two of three models exceeded the 95% accuracy target:
  - Random Forest: 99.55% accuracy
  - Logistic Regression: 97.14% accuracy  
  - Neural Network: 93.86% accuracy
- **Model Comparison Completed:** I compared three distinct algorithms (Random Forest, Logistic Regression, Neural Network) with comprehensive cross-validation metrics
- **Interpretable Results:** Logistic Regression provides interpretable coefficients that can help farmers understand feature importance
- **Future Work:** Feature importance analysis from Random Forest to identify top 3-5 most critical features

---

## 5. References

[1] A. Afzal et al., “Incorporating soil information with machine learning for crop recommendation to improve agricultural output,” Nature, 15, 8560, March 2025.

[2] S. Vhatkar et al., “Enhancing prediction of crop yield and soil quality classification using machine learning,” ScienceDirect, 14, 103418, June 2025.

[3] E. Elbasi et al., “Crop prediction model using machine learning algorithms,” Applied Sciences, 13, 9288, July 2023. 

---
