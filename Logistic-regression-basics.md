## Logistic regression:
 Logistic regression, despite its name, **is a linear model for classification** rather than regression.
 In this model, the probabilities describing the possible outcomes of a single trial are modeled using a logistic function.
* Classification:
  • Binary Classifier
  • Multinomial Classifier
* Applications:
 • Email Filtering: Spam / Not-Spam
 • Tumor Detection: Cancer / No-Cancer
* In logistic regression, the probability that Y belongs to a particular category ,
 `p(X) = Pr(Y= 1|X)`


### Sigmoid function:
A sigmoid function is a mathematical function with an "S"-shaped curve (sigmoid curve).
It maps any real-valued input to a value between 0 and 1, making it useful for modeling probabilities and binary outcomes.

### theta (θ): 
In logistic regression, theta (θ) represents a vector of parameters that the model learns during training. These parameters play a crucial role in determining the decision boundary between classes and ultimately making predictions.

During the training process, the goal is to find the values of theta that minimize a cost function. This is typically done using optimization algorithms like gradient descent. The cost function measures the difference between the predicted outputs and the actual labels in the training data.

So, in the context of your code, 'theta" is a vector containing the coefficients for each feature in your dataset. The gradient_descent function updates the values of "theta" during each iteration to minimize the cost function and improve the model's predictive accuracy.


### the regression coefficient:
 In the context of linear regression, the regression coefficient refers to the coefficients **(weights)** assigned to the independent variables in the regression equation. In a simple linear regression, with one independent variable X and one dependent variable Y, the linear regression equation takes the form: In the context of linear regression, the regression coefficient refers to the coefficients (weights) assigned to the independent variables in the regression equation. In a simple linear regression, with one independent variable X and one dependent variable Y, the linear regression equation takes the form:
`Y = βο + βι· Χ + €`
Here:
• Y is the dependent variable,

• X is the independent variable,

•Bo is the intercept (the value of Y when X is Zero

•B₁ is the regression coefficient for the independent variable X,

•€ is the error term. 

* The coefficients Bo and B₁ are estimated from the data during the model training process. The goal of linear regression is to find the values of Bo and B₁ that minimize the sum of squared differences between the predicted values and the actual values of the dependent variable.* 
