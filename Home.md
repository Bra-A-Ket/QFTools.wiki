# What this program is.
I aim to design QFTools such that essential but maybe annoying brute-force calculations in QFT can be automated. This condition includes that the user of this tools knows the principle of the calculation. Or in other words, if one does not know what they put into this program, one don't know what the output is about.

***

# What this program is not.
This program can not be used to get the complete solution to a computational problem. E.g., if one want to get the n-point correlator function for a phi^n theory, one has to calculate the series expansion of the vacuum expectational value for interacting fields by hand - QFTools only applies the Wick theorem, which is only valid for the free vacuum. In other words, QFTools is designed to just save you some time.