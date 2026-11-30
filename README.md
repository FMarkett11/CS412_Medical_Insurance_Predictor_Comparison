This project does not aim to be an actual medical insurance predictor. It is capable of doing that, but its main goal is to analyze and compare multiple machine learning methods and models to determine which method provides the best generalization. 

Why predict medical insurance charges?
Individual expenses vary significantly, being able to predict them can provide a lot of benefit.

PERSONAL
Citizens want to know how much their Medicare could cost and what inputs attribute to it.
INSURANCE
Providers can use cost estimates to better understand and assess expected expenses.

The main research question is
How do optimization, model complexity, input features, and L2/ridge regularization affect prediction accuracy?

The key takeaways are:
Batch gradient descent closely matched OLS with the tested learning rate and iteration count.
Stronger Ridge penalties increased test error in this experiment cross-validation selected lambda = 1 (closest to 0).
Polynomial degrees 2–4 reduced training error but made test RMSE significantly worse.
Input selection found the lowest RMSE after removing region.

Limitations:
One public dataset and one fixed train/test split. Dataset was small.

NEXT STEPS
Test additional data splits, get more data, maybe work alongside an actual Medicare company to make more applicable.

More information can be seen in the final project proposal aswell as the notebook itself. 
