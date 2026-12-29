# Steam Players Comparison

How closely does time spent playing Steam games relate to the experience points (XP) players earn?

![Steam Players Comparison hours and XP chart](Steam%20Data%20Linear%20Regression/Hours%20and%20XP%20Comparison.png)

## Reading the chart

The chart compares playing time with XP in the Steam Country Dataset. I cleaned the data, put values on a common scale and compared three ways to estimate XP from hours played.

**Result:** The reported fit was about 0.99 on a scale where 1 represents a perfect fit (R²). That describes the relationship in the analysed data. It does not guarantee an accurate prediction for an individual player.

**Methods:** Linear regression and two variations called L1 and L2 regression.
