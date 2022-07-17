<sub>[Home](./) > [Machine Learning](Machine-Learning)</sub>

# Gradient Descent
- When using Gradient Descent, all features should have a similar scale
  - This will reduce the time needed to converge (find the global minimum)
- For Linear Regression, the MSE (Mean-Squared-Error) cost function is convex meaning it resembles a bowl and has a global minimum
- Gradient Descent Algorithms
  - Batch Gradient Descent
    - Requires the entire training set for each iteration making it computationally costly and possibly unusable for large datasets
  - Stochastic Gradient Descent
    - Uses a random instance in the training set for every step
    - Computes gradients based on a single instance
    - Runs much faster as it only is using a single instance, however, introduces potential jumping in the cost function based on the random instance used
    - Will continue to jump around even when reaching the minimum due to the use of a single random instance
    - Has a better chance of finding values close to the global minimum when the cost function is very irregular (i.e. has local minimums and plateaus)
    - One solution is to gradually decrease the learning rate
      - Learning Schedule - the function that determines the learning rate at each iteration
    - Training instances must be independent and identically distributed - i.e. select instances randomly or shuffle the training set before each epoch (round of training on the training set)
  - Mini-batch Gradient Descent
    - Gradients computed at each step on a smaller random set of instances
    - Similar to Stochastic, one must control the learning rate decreasing it over time to allow it to reach the minimum