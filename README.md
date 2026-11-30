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

Additional Coding References

https://scikit-learn.org/stable/

https://numpy.org/doc/2.5/

https://matplotlib.org/stable/index.html

https://pandas.pydata.org/docs/

https://docs.python.org/3/

https://medium.com/geekculture/regularization-using-pipeline-gridsearchcv-f377946e39d1 

https://www.geeksforgeeks.org/machine-learning/k-fold-cross-validation-in-machine-learning/

https://www.geeksforgeeks.org/machine-learning/performing-feature-selection-with-gridsearchcv-in-sklearn/

https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html

https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html

https://www.geeksforgeeks.org/machine-learning/ml-ridge-regressor-using-sklearn/

https://medium.com/@adnan.mazraeh1993/scikit-learn-from-zero-to-hero-part-3-ridge-regression-and-classification-6e2408d226b2

https://www.mathworks.com/help/stats/scikitlearnmodelpredict.html

And many stackoverflow articles. Most of my coding help and prior ML knowledge came from.

https://www.udemy.com/user/mike-x-cohen/

Along with this course, the actual CS 412 material was very beneficial, I utilized every ML_X slideshow to an extreme when creating this project. I also used a few of the DL slides, though admittedly to a less extreme extent. Thank you for providing the necessary materials considering the strange circumstances.
