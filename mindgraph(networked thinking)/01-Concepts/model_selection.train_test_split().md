---
cssclasses:
  - machine-learning
---

**Split** *array* or *matrices* into random test and train subsets.

sklearn.***model_selection***.***train_test_split***(
_*arrays_,
_test_size=None_, 
_train_size=None_, 
_random_state=None_, 
_shuffle=True_, 
_stratify=None_)

1. arrays - for example, X, y
2. test_size - 0.0 -> 1 (data for test set)
3. train_size - 0.0 -> 1 (data for train set) 
> What if test_size + train_size < 1?
> Then, we will not use the whole data.

4. random_state - using [[PRNG (pseudo-random number generator)]] to create seed
	random_state = **2** -> first split
	random_state = **3** -> second split
	random_state = **2** -> **same** as first split
5. shuffle - shuffle the data (default = **True**)
6. stratify - if shuffle = **False**, then stratify must be **None**.
	[[Stratified sampling]]

Example,

	strat_train_set, strat_test_set = train_test_split(
	housing, test_size=0.2, stratify=housing["income_cat"], random_state=42)

Note that **stratify**=housing["income_cat"], that's mean each **strata** must be splitted in **homogenous** subsets.
