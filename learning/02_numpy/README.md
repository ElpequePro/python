# Introduction to NumPy for Data Science

NumPy is a fundamental library for numerical computing in Python, providing support for large, multi-dimensional arrays and matrices, along with a collection of mathematical functions to operate on these arrays efficiently.

## Objectives
- Understand NumPy arrays and their advantages over Python lists.
- Perform mathematical operations on arrays.
- Use NumPy for data manipulation and analysis.
- Apply broadcasting and vectorization techniques.

## Key Concepts
- Creating and manipulating NumPy arrays (ndarray).
- Array indexing, slicing, and reshaping.
- Mathematical operations (addition, multiplication, etc.).
- Statistical functions (mean, median, standard deviation).
- Random number generation and linear algebra operations.

## Detailed Exercises
Complete the following tasks in the `exercise.py` file to reinforce the key concepts:

1. **Array Creation**: Create NumPy arrays from Python lists, using functions like `zeros()`, `ones()`, `arange()`, and `linspace()`. Demonstrate the difference between 1D, 2D, and 3D arrays.  
   *This exercise introduces various ways to create NumPy arrays, highlighting their efficiency and versatility compared to Python lists for numerical computations.*

2. **Array Indexing and Slicing**: Create a 2D array and practice accessing elements by index, slicing rows and columns, and using boolean indexing to filter elements.  
   *This exercise covers essential array indexing techniques, crucial for efficient data access and manipulation in scientific computing.*

3. **Array Operations**: Perform element-wise operations (addition, subtraction, multiplication, division) on arrays. Demonstrate broadcasting with arrays of different shapes.  
   *This exercise demonstrates vectorized operations and broadcasting, which enable fast, element-wise computations without explicit loops.*

4. **Mathematical Functions**: Use NumPy functions to calculate mean, median, standard deviation, and variance of an array. Apply trigonometric functions (sin, cos, tan) to an array of angles.  
   *This exercise introduces statistical and mathematical functions, fundamental for data analysis and scientific computations in NumPy.*

5. **Array Reshaping**: Create a 1D array and reshape it into different 2D configurations. Use `flatten()` and `ravel()` to convert multi-dimensional arrays to 1D.  
   *This exercise teaches array reshaping operations, essential for adapting data structures to different computational needs.*

6. **Random Number Generation**: Generate random arrays using `numpy.random` functions. Create random integers, floats, and arrays from normal distributions.  
   *This exercise covers random number generation, important for simulations, sampling, and creating test datasets in data science.*

7. **Linear Algebra**: Perform matrix multiplication using `dot()` or `@` operator. Calculate eigenvalues and eigenvectors of a matrix using `numpy.linalg`.  
   *This exercise introduces linear algebra operations, foundational for many machine learning and data analysis algorithms.*

8. **Data Analysis Application**: Create a dataset of random numbers representing temperatures. Calculate statistical measures and identify outliers using NumPy operations.  
   *This exercise applies NumPy concepts to a practical data analysis scenario, demonstrating real-world temperature data processing.*
