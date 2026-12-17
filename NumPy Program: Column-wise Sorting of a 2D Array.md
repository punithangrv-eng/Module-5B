# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program

```python
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))
data = []
for i in range(rows):
    row = list(map(int, input(f"Enter row {i+1} elements: ").split()))
    data.append(row)

arr = np.array(data)
sorted_arr = np.sort(arr, axis=0)

print("Original 2D Array:")
print(arr)
print("Column-wise Sorted Array:")
print(sorted_arr)
```

## Output

```
Enter number of rows: Enter number of columns: Enter row 1 elements: Enter row 2 elements: Enter row 3 elements: Original 2D Array:
[[9 2 7]
 [4 8 1]
 [6 3 5]]
Column-wise Sorted Array:
[[4 2 1]
 [6 3 5]
 [9 8 7]]
```

![Output](images/numpy_column_sort.png)

## Result

Thus, the NumPy program to sort a 2D array column-wise in ascending order using `np.sort(..., axis=0)` was executed successfully.
