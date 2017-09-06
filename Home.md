Welcome to the visualComparator wiki!

# GUI basics

![GUI](https://i.imgur.com/sclkwEx.png)

**A**: full or relative location of first data set (.mat file)

**B**: full or relative location of second data set (.mat file) 

**C**: choose the split of variables:
* Default: in this case, variables are split in half for comparison. For example, if your two data sets comprise of 20 variables each, then the first set will be variables 1 to 10 and the second set will be variables 11 to 20 (numbers refer to column ordering in the .mat files)
* Custom Bi: if you choose this option, you can input your own custom grouping. Type the two groupings that you want in the two text fields. Standard MATLAB syntax applies i.e. single numbers correspond to single variables, `2:5` means summation of columns 2 to 5 (inclusive), you can write `[1,4,8:10]` to choose columns 1, 4, 8, 9 and 10  etc.

**D**: run the analysis

**E**: clear all fields







