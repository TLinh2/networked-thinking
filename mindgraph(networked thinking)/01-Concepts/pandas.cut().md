---
cssclasses:
  - machine-learning
---

pandas.cut(_x_, _bins_, _right=True_, _labels=None_, _retbins=False_, _precision=3_, _include_lowest=False_, _duplicates='raise'_, _ordered=True_)
**Bin** values into discrete intervals.
or
**Convert** continuous values into discrete values.

For example, if you want to predict ages, it can be any numbers, that's continuous values.
What if you want **discrete** values instead of **continuous** value? If you want to segment and sort datas into intervals like (0 -> 20, 20 -> 40, 40 -> 60,...). These intervals are called **bins**.
Use **pandas.cut**()

Example of code,
	*The following code uses the pd.cut() function to create an*
	*income category attribute with five categories (labeled from 1 to 5);*
	*category 1 ranges from 0 to 1.5 (i.e., less than $15,000), category 2 from 1.5*
	*to 3, and so on:*
	
	housing["income_cat"] = pd.cut(housing["median_income"],
	bins=[0., 1.5, 3.0, 4.5, 6., np.inf],
	labels=[1, 2, 3, 4, 5])

![[pandas-cut.png]]

https://pandas.pydata.org/docs/reference/api/pandas.cut.html