Welcome to the visualComparator wiki!

Please credit this tool by referencing the following paper:

> M. Sun, I. Konstantelos and G. Strbac, “Evaluating Composite Approaches to Modelling High-Dimensional Stochastic Variables in Power Systems”, _Power Systems Computation Conference (PSCC)_, Genoa, 2016.

# Aim 

This tool has been developed to compare two high-dimensional data sets for different purposes:
* Determine whether two data sets contain the same data or are substantially different
* Determine the likelihood that two data sets have been generated from the same underlying model

# Input

![GUI](https://i.imgur.com/sclkwEx.png)

**A**: Browse file system and choose data set #1 (.mat file)

**B**: Browse file system and choose data set #2 (.mat file)

**C**: choose the split of variables:
* **Default**: in this case, variables are split in half for comparison. For example, if your two data sets comprise of 20 variables each, then the first set will be variables 1 to 10 and the second set will be variables 11 to 20 (numbers refer to column ordering in the .mat files)
* **Custom Bi**: if you choose this option, you can input your own custom grouping. Type the two groupings that you want in the two text fields. Standard MATLAB syntax applies i.e. single numbers correspond to single variables, `2:5` means summation of columns 2 to 5 (inclusive), you can write `[1,4,8:10]` to choose columns 1, 4, 8, 9 and 10  etc.

**D**: run the analysis

**E**: clear all fields

# Output

### Marginals

The top two plots are ecdf (empirical cumulative distribution function) comparisons between the two datasets. More precisely, the leftmost top figure shows ecdf of data set#1 (blue) and data set#2 (dotted red) for the first set (e.g. summation of variables 1 to 10 in the above example). The rightmost top figure shows ecdf of data set#1 (blue) and data set#2 (dotted red) for the second set (e.g. summation of variables 11 to 20 in the above example). 

The blue and red curves should, ideally, match (almost) exactly if the data sets come from the same underlying model.

The vertical yellow line highlights the maximum deviation between the two (deviation magnitude is shown in the plot title as MVD – maximum vertical deviation). 

The Kolmogorov-Smirnoff test is used to extract a p-value from this comparison. This p-value can be interpreted as the likelihood that such an MVD can be observed if the two datasets have been obtained from the same underlying model. For a good match between historical and sampled data, this p-value must be high, ideally above 0.05. 

However, it is important to keep in mind that:
*  variable aggregation reduces the power of this test. When many variables are aggregated together, we would expect p-value to be much higher (e.g. > 0.1) in most cases. 
* Statistical tests cannot be used to accept the null hypothesis (in this case H0: data set #1 and #2 originate from the same model), but rather can be used to reject the null hypothesis. 

### Scatter plots

The two plots in the middle row are scatter plots. The leftmost figure (blue) shows scatter plot of data set#1 while the rightmost figure (red) shows scatter plot for data set#2. In this case, we want to ensure that the two figures look similar i.e. variables occupy the same area of the state space and dependence structure is largely the same. Note that figure scales have been programmed to be the same in both plots to facilitate direct visual comparison.

We also plot the convex hull of the data sets; pink for data set#1 and cyan for data set#2. This is to help detect outlying points that may not be easily visible. 

To assist this visual comparison, we also display three key attributes in the plot titles which should have roughly the same values; Pearson, Kendall and Spearman correlation coefficients. 

Note that when comparing between two individual variables,  it is less likely that these statistical attributes will match very closely; when aggregating many variables together, the matching is expected to be much closer. 

### Heat maps

The two plots in the bottom are grey-scale heat maps (similar to a 2-d histogram) to facilitate visual comparison in the case of a prohibitively large number of points in the aforementioned scatter plots. Color is related to point density, where black means low density and white means high density. Figure scales have been programmed to be the same in both plots to facilitate direct visual comparison. The user should ensure that the shapes between the two plots look similar (e.g. same angle, same areas of the state space occupied with roughly the same density of points etc.).








