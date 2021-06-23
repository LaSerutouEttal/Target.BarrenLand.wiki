## Table of Contents

### Definitions
**point**: A set of coordinates.

**result set**: The final printed or returned array of sorted patches of fertile land.

## Solving the Problem

### Calculating and "touching" barren land

Our barren land is provided via input in the form of an array containing [{ "x y a b" } ... ] where x and y represent the coordinates of the bottom left corner. The upper right corner is determined by coordinates a and b. The array can contain any number of these four-coordinate sets.

One way to account for both barren land as well as fertile land is to use a coordinate system that is represented by objects with three properties each:

`
const coordinate = {
  xCoordinate: 0,
  yCoordinate: 0,
  touched: false
};
`

The presence of the `xCoordinate` and `yCoordinate` properties are mostly self-explanatory, but the `touched` property may not be so. It denotes a coordinate that has been examined in either of the two main stages of the program: calculating the total barren land or calculating the patches of fertile land. When a coordinate is "touched", we know not to count it when calculating fertile land.

The first stage of the program is dedicated to "touching" all barren land, so that we know not to count it as fertile. We loop through all coordinates and check against given barren boundaries, so by the end of this step all positions are accounted for and marked as touched or untouched. If a point 

### Calculating and sorting fertile land

After the first stage, which accounts for all barren land, the program iterates through coordinates again until it finds a block of contiguous "untouched" coordinates, setting each of them to `touched: true` and adding the total area to the final array of fertile patches (result set). Setting the coordinates as "touched" as the program iterates ensures that no fertile land will be double-counted in the result set.

After all coordinates have been marked as "touched", the final result set can be sorted by calling the built in `sort` function. An example of the syntax:

`
var areas = [100, 24, 45, 8, 90, 10];
points.sort(function(a, b){return b-a});
`

## Testing the Program

The following are my test cases for the program and descriptions of what they represent.



| Name          | Sample Input  | Sample Output |
| ------------- | ------------- | ------------- |
| Test Case 1   | {“0 292 399 307”}                                                        | "116800 116800"             |
| Test Case 2   | {“48 192 351 207”, “48 392 351 407”, “120 52 135 547”, “260 52 275 547”} | "22816 192608"              |
| Test Case 3   | {"0 0 399 599"}                                                          | "There is no fertile land." |
| Test Case 4   | {"0 0 0 0"}                                                              | "240000"                    |

### Test Case 1

The first test case given by the problem description. It consists of a patch of barren land that subdivides the space into two patches of fertile land with a horizontal patch of barren land.

![](https://github.com/LaSerutouEttal/Target.BarrenLand/blob/main/testCases/testcase1.png)

### Test Case 2

![](https://github.com/LaSerutouEttal/Target.BarrenLand/blob/main/testCases/testcase2.png)

### Test Case 3

### Test Case 4

### Test Case 5

### Test Case 6

## Choosing the Language


## Original Problem Description

You have a farm of 400m by 600m where coordinates of the field are from (0, 0) to (399, 599). A portion of the farm is barren, and all the barren land is in the form of rectangles. Due to these rectangles of barren land, the remaining area of fertile land is in no particular shape. An area of fertile land is defined as the largest area of land that is not covered by any of the rectangles of barren land. 

Read input from STDIN. Print output to STDOUT 

### Input

You are given a set of rectangles that contain the barren land. These rectangles are defined in a string, which consists of four integers separated by single spaces, with no additional spaces in the string. The first two integers are the coordinates of the bottom left corner in the given rectangle, and the last two integers are the coordinates of the top right corner. 

### Output

Output all the fertile land area in square meters, sorted from smallest area to greatest, separated by a space. 

