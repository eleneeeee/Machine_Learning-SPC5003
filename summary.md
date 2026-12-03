# Model Results Summary

## 1. Linear Regression

**Dataset:** Synthetic building data containing 500 examples, with floor area and insulation score used to predict heating demand.

**Model:** A linear regression model trained using gradient descent.

**Results:**

| Measurement | MSE |
|---|---:|
| Training | 62.62 |
| Validation | 59.66 |
| Test | 60.05 |

**Evaluation:**

The training, validation and test errors are very similar. This suggests that the model generalises consistently to unseen data, with no obvious evidence of overfitting. The loss curve was plotted to monitor training convergence.

## 2. Logistic Regression

**Dataset:** Synthetic data containing 600 student examples. Study hours and attendance were used to predict whether a student passes or fails.

**Model:** Logistic regression trained using gradient descent and binary cross-entropy loss.

**Results:**

| Measurement | Result |
|---|---:|
| Test accuracy | 81.7% |
| Precision | 80.2% |
| Recall | 93.2% |
| F1 score | 86.3% |

**Evaluation:**

The model achieved a recall of 93.2%, meaning it identified most students who passed. Its precision was 80.2%, showing that some students predicted to pass actually failed. The results suggest that the model is particularly effective at identifying positive cases.

## 3. Multi-layer Perceptron (MLP)

**Dataset:** Synthetic data containing 1,000 two-dimensional examples. The model was trained to classify data into two classes using a nonlinear relationship.

**Model:** A neural network with two hidden layers containing 16 neurons each, using ReLU activation functions and a sigmoid output. The model was trained using Adam and binary cross-entropy loss.

**Results:**

| Measurement | Result |
|---|---:|
| Test accuracy | 84.5% |
| Precision | 83.8% |
| Recall | 86.3% |
| F1 score | 85.0% |

**Evaluation:**

The MLP achieved better test accuracy than the logistic regression model. Its precision and recall are relatively balanced, suggesting that it can identify both classes reasonably well. The hidden layers allow the network to learn nonlinear patterns that a basic logistic regression model may not capture.

## 4. Convolutional Neural Network (CNN)

**Dataset:** Synthetic image data containing 1,000 grayscale images of size 16 × 16 pixels. The images represented either horizontal or vertical lines, with random noise added.

**Model:** A CNN using two convolutional layers, ReLU activation, max pooling and a final fully connected classification layer. The model was trained using Adam and cross-entropy loss.

**Results:**

| Measurement | Result |
|---|---:|
| Test accuracy | 100% |

**Evaluation:**

The CNN correctly classified all 200 images in the test dataset, achieving 100% test accuracy. The convolutional layers helped the model identify spatial patterns in the images. However, the dataset contains simple artificial patterns, so this result does not necessarily mean the model would perform equally well on complex real-world images.

## Overall Conclusion

The four models demonstrate different approaches to machine learning.

Linear regression was used to predict a continuous value, while logistic regression and the MLP were used for binary classification. The CNN was designed specifically for image classification.

The MLP achieved 84.5% test accuracy, compared with 81.7% for logistic regression. This suggests that the additional hidden layers helped capture nonlinear relationships in the synthetic dataset.

The CNN achieved the highest test accuracy at 100%, although its task was based on relatively simple synthetic images. The results demonstrate how different model architectures can be suited to different types of data and prediction tasks.

Training and validation loss curves were plotted for the models to monitor convergence and assess their performance during training.
