# Data-Science-Fundamentals-Python-SQL
Learning projects and exercises from the IBM Data Science Fundamentals with Python and SQL specialization.

Start Date: 2026-10-07

## Course Notes 

## IBM Tools for Data Science — Notes (2026-10-16)
**Completed:** 2026-10-16

#### Key Takeaways:
- **Python:** Basic arithmetic operations and the use of code cells.
- **Jupyter Notebook:** Environment for combining code, text, and execution results.
- Difference between code cells and Markdown cells
- **Markdown:** Basic syntax for headings, lists, and tables.
- **Machine Learning:** Introduction to supervised learning (classification and regression), unsupervised learning, and reinforcement learning.
- **Git and GitHub:** Basic concepts of repositories, commits, cloning, forks, and pull requests.
## Python for Data Science & AI: Hands-On Development (Course no.2) 

### Notes:
2026-12-3 back from a break resulting from starting both studies and work simultaneously

- Introduction to python
- Tuples, List, dictionaries
- Branches (IF, ELIF, ELSE, OR, AND)
- Loops (FOR, WHILE, RANGE)

**Reading files with open**:
- file = open('file.txt', 'r') # Opening a file r(read), w(writing), a(appending)
- line1 = file.readline()  # Reads the first line of the text file
- we can use loops and if operations to read files
- file.close() # Close the file
- file.seek(10)  # Move to the 11th byte (0-based index)
- characters = file.read(5)  # Read the next 5 characters
```python
Pandas:
- df = pd.read_csv('your_file.csv')  # To read a  CSV (Comma-Separated Values) file in python we can use the pd.read_csv() function
- print(s[2])  # Access the element with label 2
- print(s.iloc[3]) # Access the element at position 3
- print(s[1:4])   # Access a range of elements by label
- values: #Returns the Series data as a NumPy array.
- index: #Returns the index (labels) of the Series.
- shape: #Returns a tuple representing the dimensions of the Series.
- size: #Returns the number of elements in the Series.
- mean(), sum(), min(), max(): #Calculate summary statistics of the data.
- unique(), nunique(): #Get unique values or the number of unique values.
- sort_values(), sort_index(): #Sort the Series by values or index labels.
- isnull(), notnull(): #Check for missing (NaN) or non-missing values.
- apply(): #Apply a custom function to each element of the Series.
- print(df['Name'])  # Access the 'Name' column
- print(df.iloc[2])   # Access the third row by position
- print(df.loc[1])    # Access the second row by label
- print(df[['Name', 'Age']])  # Select specific columns
- print(df[1:3])             # Select specific rows
```
**Numpy** (Numerical Python):
```python
- pip install numpy #install numpy
- import numpy as np #import numpy
- np.array() # creating  array
- # Array attributes
- print(arr_2d.ndim)  # ndim : Represents the number of dimensions or "rank" of the array.
- print(arr_2d.shape)  # shape : Returns a tuple indicating the number of rows and columns in the array.
- print(arr_2d.size) # size: Provides the total number of elements in the array.
- total = np.sum(arr)  #Sum and Mean
- average = np.mean(arr)
- max_val = np.max(arr) #Maximum and Minimum Values
- min_val = np.min(arr) 
- reshaped_arr = arr.reshape(2, 3) #Reshaping
- transposed_arr = arr.T #Transposition
- result = np.dot(matrix1, matrix2) #Matrix Multiplication
```
 
