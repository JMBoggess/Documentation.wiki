<sub>[Home](./) > [Python](Python) > [Matplotlib](Python-Matplotlib)</sub>

# Sorting to plot
When attempting to plot a line, if the X-axis data is not sorted, it will result in multiple lines rather than a single continuous line. To correct, the X-axis data must be in sort order. If the data is not sorted prior to creating any related lists or arrays, sorting the data becomes difficult as multiple lists must be sorted together to ensure the data still lines up. There are solutions online using methods like `zip` to join X and y data first, then sort, and then unzip. However, if there are more than two lists (e.g. transformed X, y predicted values, etc.) this method becomes more difficult.

The following produces a list of indices and then retrieves the data in that order for plotting. This example retrieves the sorted indices (X_order) and then plots a blue-scatter (b.) and red line (r-).

```python
X_order = np.argsort(X.ravel())

plt.plot(X[X_order], y[X_order], 'b.')
plt.plot(X[X_order], y_pred[X_order], 'r-')
```
