## Table of Contents

## Solving the Problem

### Calculating Barren Land

Our barren land is provided via input in the form of an array containing [{ "x y a b" } ... ] where x and y represent the coordinates of the bottom left corner. The upper right corner is determined by coordinates a and b. The array can contain any number of these four-coordinate sets.



## Original Problem Description

You have a farm of 400m by 600m where coordinates of the field are from (0, 0) to (399, 599). A portion of the farm is barren, and all the barren land is in the form of rectangles. Due to these rectangles of barren land, the remaining area of fertile land is in no particular shape. An area of fertile land is defined as the largest area of land that is not covered by any of the rectangles of barren land. 

Read input from STDIN. Print output to STDOUT 

### Input

You are given a set of rectangles that contain the barren land. These rectangles are defined in a string, which consists of four integers separated by single spaces, with no additional spaces in the string. The first two integers are the coordinates of the bottom left corner in the given rectangle, and the last two integers are the coordinates of the top right corner. 

### Output

Output all the fertile land area in square meters, sorted from smallest area to greatest, separated by a space. 

