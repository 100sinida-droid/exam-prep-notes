# AWS Certified AI Practitioner (AIF-C01) — Free 10-Question Sample (2027)

> Independent study material by Namho Shin. Not affiliated with or endorsed by Amazon Web Services (AWS). AWS and AWS Certified AI Practitioner are trademarks of Amazon.com, Inc. or its affiliates. All practice questions are original. Always confirm current exam details on the official AWS Certification website.

10 questions picked from the workbook *The AI Practitioner: 100 Questions on AWS AI Services, Generative AI and Responsible AI (AIF-C01)* — the opening Q1–Q10 (Part 1: Fundamentals of AI and Machine Learning). Answer them first, then check the answer key and the explanations below.

- Areas: Fundamentals of AI and Machine Learning (20) / Fundamentals of Generative AI (20) / Applications of Foundation Models (20) / Guidelines for Responsible AI (20) / Security, Compliance and Governance for AI Solutions (20)

## Questions

### Q1 · AI vs ML vs DL - Distinguish artificial intelligence, machine learning, and deep

A company wants to understand how artificial intelligence, machine learning, and deep learning relate to one another in terms of scope and methodology. Which statement accurately describes this relationship?

- **A.** Machine learning and deep learning are entirely separate fields that happen to use the same data, while artificial intelligence is limited to rule-based systems
- **B.** Deep learning is a subset of machine learning, which is itself a subset of artificial intelligence, with deep learning using multi-layer neural networks to learn representations automatically
- **C.** Artificial intelligence and machine learning are synonymous terms, while deep learning refers only to unsupervised clustering techniques
- **D.** Deep learning is broader than machine learning because it encompasses symbolic reasoning, expert systems, and handcrafted feature engineering

### Q2 · Supervised Learning

A data science team needs to build a model that predicts whether an email is spam or not spam. Which type of machine learning approach is most appropriate for this task?

- **A.** Reinforcement learning, because the model will learn from trial-and-error interactions with the email system
- **B.** Supervised learning, because the model requires labeled training examples where each email is tagged as spam or not spam
- **C.** Unsupervised learning, because the model can discover spam patterns without needing labeled examples
- **D.** Semi-supervised learning, because it exclusively requires a small number of labeled examples and no unlabeled data

### Q3 · Unsupervised Learning - Recognize pattern discovery in unlabeled data without ta

A retail analyst wants to group customers into segments based on purchasing behavior without having any predefined customer categories. Which machine learning technique should the analyst use?

- **A.** Supervised learning with a decision tree classifier, because it needs labeled customer segments to train effectively
- **B.** Reinforcement learning, because the analyst can reward the model for correctly grouping customers
- **C.** Unsupervised learning such as k-means clustering, because it discovers natural groupings in data without requiring labeled target variables
- **D.** Regression analysis, because it predicts continuous values that can then be rounded into customer segments

### Q4 · Reinforcement Learning - Understand agent-environment interaction via reward sig

An engineering team is developing a robotic arm that learns to grasp objects by trying different strategies and receiving feedback. Which characteristic best defines this learning approach?

- **A.** The agent learns by minimizing a loss function computed against a set of labeled training examples
- **B.** The agent learns by optimizing its policy through trial-and-error interactions with an environment that provides reward signals
- **C.** The agent learns by discovering hidden structures in unlabeled data through dimensionality reduction
- **D.** The agent learns by memorizing patterns from historical records and applying them to new situations without any feedback

### Q5 · Regression Tasks - Select models for predicting continuous numerical values

A real estate company needs to predict the exact sale price of a house based on its square footage, number of bedrooms, and neighborhood. Which type of machine learning task does this represent?

- **A.** Classification, because the model assigns each house to a price category
- **B.** Regression, because the model predicts a continuous numerical value representing the sale price
- **C.** Clustering, because the model groups houses into segments based on similar characteristics
- **D.** Anomaly detection, because the model identifies houses with unusual pricing patterns

### Q6 · Classification Tasks - Select models for assigning discrete class labels to inpu

A healthcare provider wants to build a model that determines whether a patient's medical symptoms indicate a specific disease or a healthy condition. Which machine learning task should they implement?

- **A.** Regression, because the model needs to predict a numerical health score for each patient
- **B.** Reinforcement learning, because the model learns through patient feedback over time
- **C.** Classification, because the model assigns each patient input to a discrete class label such as diseased or healthy
- **D.** Unsupervised learning, because the model discovers disease patterns from unlabeled medical records

### Q7 · Training Phase - Define the process of optimizing model weights on training data

During the development of a fraud detection model, engineers iteratively adjust the model's internal parameters to reduce prediction errors on historical transaction data. Which phase of the machine learning lifecycle does this describe?

- **A.** Inference, because the model is being applied to historical data to generate predictions
- **B.** Validation, because the model's parameters are being tuned using a separate evaluation dataset
- **C.** Training, because the model's weights are being optimized through iterative adjustments on the training dataset
- **D.** Feature engineering, because the engineers are transforming raw transaction data into model-ready inputs

### Q8 · Validation Phase - Explain the role of validation sets in hyperparameter tuning

A machine learning engineer is tuning the hyperparameters of a neural network model for image classification. Why is it important to use a separate validation set rather than the training set for this purpose?

- **A.** Because hyperparameters tuned on the training set can lead to overfitting, while a validation set provides an unbiased estimate of how well the model generalizes
- **B.** Because the validation set contains the same data as the training set, allowing faster convergence
- **C.** Because the validation set is used to train the model's weights, while the training set is reserved for inference
- **D.** Because hyperparameters cannot be modified once training begins, so the validation set serves as the final model output

### Q9 · Inference Phase

After a sentiment analysis model has been fully trained and validated, a company deploys it to analyze customer reviews in real time. Which phase of the machine learning lifecycle is the model executing during this deployment?

- **A.** Training, because the model is processing new data to improve its accuracy over time
- **B.** Validation, because the model is being evaluated against a holdout set of customer reviews
- **C.** Inference, because the trained model is applying its learned patterns to new, unseen customer reviews to generate predictions
- **D.** Data preprocessing, because the model is converting raw text reviews into numerical representations

### Q10 · Features and Labels - Differentiate input variables from target outputs in datas

A data scientist is preparing a dataset to predict employee attrition. The dataset includes columns for employee tenure, salary, number of projects completed, and whether the employee left the company. Which column represents the label (target variable) in this supervised learning task?

- **A.** The column indicating whether the employee left the company, because it is the outcome the model is trying to predict
- **B.** The column for employee tenure, because it is the primary input variable used by the model
- **C.** The column for number of projects completed, because it contains the most numerical values
- **D.** The column for salary, because it provides the most predictive signal for the model

## Answer key

| Question | Answer |
| --- | --- |
| Q1 | B |
| Q2 | B |
| Q3 | C |
| Q4 | B |
| Q5 | B |
| Q6 | C |
| Q7 | C |
| Q8 | A |
| Q9 | C |
| Q10 | A |

## Explanations

**Q1 — B.** Artificial intelligence is the broadest field, encompassing any technique that enables machines to mimic human intelligence. Machine learning is a subset of AI focused on learning patterns from data rather than following explicit rules. Deep learning is a further subset of machine learning that uses multi-layer neural networks to automatically learn hierarchical representations. The statement about machine learning and deep learning being entirely separate fields is incorrect because deep learning is a specialized approach within machine learning. Describing AI and machine learning as synonymous ignores the broader scope of AI. Claiming deep learning is broader than machine learning reverses their actual hierarchical relationship.

**Q2 — B.** Supervised learning requires labeled input-output pairs, making it ideal for classifying emails as spam or not spam when historical emails are already tagged. Reinforcement learning involves learning through reward signals from environment interactions, not from pre-labeled examples. Unsupervised learning works with unlabeled data to discover hidden patterns, but spam classification needs known labels to learn the mapping. Semi-supervised learning uses both labeled and unlabeled data, but the statement incorrectly says it requires no unlabeled data, which contradicts its definition.

**Q3 — C.** Unsupervised learning techniques like k-means clustering discover inherent patterns and groupings in data without needing predefined labels or target variables. Supervised learning requires labeled data, but the analyst has no predefined customer segments. Reinforcement learning relies on reward signals from an agent's interactions with an environment, not on discovering clusters in static datasets. Regression predicts continuous numerical values, not discrete groupings, making it unsuitable for customer segmentation without additional post-processing.

**Q4 — B.** Reinforcement learning is defined by an agent interacting with an environment, taking actions, and learning through reward signals that indicate whether those actions were successful. The description about minimizing a loss function against labeled examples describes supervised learning, not reinforcement learning. Discovering hidden structures through dimensionality reduction refers to unsupervised learning techniques. Memorizing patterns from historical records without feedback describes a form of supervised or template-based learning, not the trial-and-error reward-driven approach of reinforcement learning.

**Q5 — B.** Predicting an exact sale price is a regression task because the output is a continuous numerical value. Classification would assign houses to discrete categories, not predict precise prices. Clustering groups data points into segments based on similarity, which does not produce a specific numerical prediction. Anomaly detection identifies unusual patterns or outliers, which is not the goal when predicting house prices. Regression models like linear regression or gradient boosting are designed to map input features to continuous target values.

**Q6 — C.** Classification is the correct task because the goal is to assign patients to discrete categories like diseased or healthy based on their symptoms. Regression predicts continuous values, not discrete class labels, making it inappropriate for this binary decision. Reinforcement learning involves learning through reward signals from environment interactions, which does not match the scenario of assigning labels to patient data. Unsupervised learning discovers patterns in unlabeled data, but disease diagnosis requires labeled examples where outcomes are already known.

**Q7 — C.** Training is the phase where a model's weights are iteratively adjusted to minimize errors on training data, which is exactly what the engineers are doing with the fraud detection model. Inference is when a trained model is applied to new, unseen data to make predictions, not when parameters are being optimized. Validation involves evaluating a model on a held-out dataset to tune hyperparameters, not optimizing the model's own weights on training data. Feature engineering transforms raw data into meaningful inputs but does not involve adjusting model parameters.

**Q8 — A.** A validation set is used for hyperparameter tuning because optimizing hyperparameters on the training set can cause overfitting, where the model memorizes training data instead of learning generalizable patterns. The validation set provides an unbiased evaluation of model performance on unseen data. The claim that the validation set contains the same data as the training set is incorrect since they must be separate. Stating that the validation set trains the model's weights reverses the roles, since training data optimizes weights. Hyperparameters can be modified during training, so the final statement about them being fixed is also wrong.

**Q9 — C.** Inference is the phase where a fully trained model applies its learned parameters to new, unseen data to produce predictions, which is exactly what happens when the sentiment analysis model processes real-time customer reviews. Training involves optimizing model weights on labeled data, not applying a completed model to new inputs. Validation evaluates a model on a held-out dataset to check generalization, not deploying it for live predictions. Data preprocessing transforms raw inputs into model-ready format, which is a preliminary step rather than the model execution phase itself.

**Q10 — A.** In supervised learning, the label or target variable is the output that the model aims to predict. Employee attrition status is what the model is trying to predict, making it the label. Employee tenure, salary, and number of projects completed are features, which are input variables used to make predictions, not the target. The number of numerical values in a column does not determine whether it is a feature or label, and predictive signal strength does not define the target variable either.

## More practice

- Full workbook *The AI Practitioner: 100 Questions on AWS AI Services, Generative AI and Responsible AI (AIF-C01)* ($3.99): https://payhip.com/b/k4Fws
- All workbooks in the series: https://payhip.com/namhoshin

*I am the author of the workbook linked above. Independent study material — all questions are original.*
