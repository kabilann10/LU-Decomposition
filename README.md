# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Configure the system environment variable (OPENBLAS_NUM_THREADS = "1") to limit thread execution.
2. Import the numpy library along with the lu, lu_factor, and lu_solve functions from scipy.linalg.
3. Read the coefficient matrix A from the user and store it as a NumPy array.
4. Decompose matrix A into permutation matrix P, lower triangular matrix L, and upper triangular matrix U using lu(A).

## Program:
(i) To find the L and U matrix
```
/*
Program to find the L and U matrix.
Developed by: kabilan S
RegisterNumber: 26010850
*/
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
/*
Program to find the LU Decomposition of a matrix.
Developed by: kabilan S
RegisterNumber:26010850 
*/
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor,lu_solve
A=np.array(eval(input()))
B=np.array(eval(input()))
lu,pivot=lu_factor(A)
x=lu_solve((lu,pivot),B)
print(x)
```

## Output:
![lu decomposition]()
<img width="1312" height="822" alt="image" src="https://github.com/user-attachments/assets/ac65bbb8-c958-4f8b-80ed-ca25ce1dc0c4" />
<img width="1408" height="742" alt="image" src="https://github.com/user-attachments/assets/d6229982-1868-4688-81d2-71ac7532308c" />



## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

