Kushagra Rathore 
Btech Cyber Security 4th Sem
2401410033

Fractional Knapsack Algorithm in C++
This repository contains a C++ implementation of the Fractional Knapsack problem, a classic algorithmic challenge solved using the Greedy approach. Unlike the 0/1 Knapsack problem, this version allows you to take fractions of an item to maximize the total value in a knapsack of a specific capacity.

Logic Overview

The algorithm follows a simple two-step greedy strategy:

Ratio Calculation & Sorting: It calculates the value-to-weight ratio for each item. Items are then sorted in descending order based on this ratio to prioritize those with the highest "bang for your buck".
+1

Greedy Selection:

If the knapsack can carry the entire weight of the current item, the item is added fully.

If the remaining capacity W is less than the item's weight, the algorithm takes a fraction of the item to fill the remaining space exactly and then stops.

Code Components

struct Item: A data structure used to store the value and weight of each item.

cmp function: A custom comparator that helps the sort function arrange items by their value/weight ratio.

fractionalKnapsack: The core function that processes the items and calculates the maximum total value possible.
+1

Implementation Details

Parameter	Description
W	
The maximum weight capacity of the knapsack.

Item arr[]	
An array of items, each containing a value and weight.

totalValue	
A double precision variable to store the accumulated value.

Note: The current example in the code uses a knapsack capacity of 50 units with items valued at 60, 100, and 120.

How to Run

Ensure you have a C++ compiler installed (like g++).

Save the code to a file named knapsack.cpp.

Compile and run using:

Bash
g++ knapsack.cpp -o knapsack
./knapsack
