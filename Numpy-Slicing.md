# Test1: 
<img width="1834" height="472" alt="image" src="https://github.com/user-attachments/assets/ca4ad2cb-1c27-4e27-aeb6-843f7c0a1483" />

```python
arr = np.array([10, 20, 30, 40, 50, 60, 70])
print(arr[2:5])
```
index 0 is 10
Index 1 is 20
Index 2 is 30
Index 3 is 40
Index 4 is 50
Index 5 is 60
Index 6 is 70

So slicing 2:5 means exclude index 

so the output is [30, 40, 50] 
<img width="1588" height="358" alt="image" src="https://github.com/user-attachments/assets/a400aa4d-c4a9-49b1-8b38-be06b760d75e" />

# Test2: Question 2 — Negative slicing:

```python
arr = np.array([10, 20, 30, 40, 50, 60, 70])
print(arr[-3:])
```
index -1 is : 70
Index -2 is 60
Index-3 is 50
Index-4 is 40
Index -5 is 30
Index -6 is 20
Index -7 is 10

Here when instead of specifying last index, : is specified then consider it including -1

so the answer is: [50, 60,70]
Here when instead of specifying last index, : is specified then consider it including -1

so the answer is: [50, 60,70]

<img width="1698" height="374" alt="image" src="https://github.com/user-attachments/assets/fa15e135-02b9-4f21-8390-d2b7c871b844" />


# Test 3
<img width="562" height="144" alt="image" src="https://github.com/user-attachments/assets/7526bc38-403b-450b-9d0e-9eecbe326207" />

```python
arr = np.array([10, 20, 30, 40, 50, 60, 70])
print(arr[1:6:2])
```

Index 0 is 1
Index 1 is 20
Index 2 is 30
Index 3 is 40
Index 4 is 50
Index 5 is 60
Index 6 is 70

So step 2 start from index 1 then give 2 step
so include:
Index 1
(step1: index 1 to index 2 and then index 2 to index 3)

Index 3
(step1: index 3 to index 4 and step index 4 to index 5)
Index 5

Note: index 6 should be excluded anyway since end index in not included and also step 2 does not permit it as well.

So the answer is  [20, 40, 60]

<img width="1696" height="358" alt="image" src="https://github.com/user-attachments/assets/edaf081b-cb91-4261-8ee4-81ce099d1a1d" />


# Test 4
<img width="652" height="126" alt="image" src="https://github.com/user-attachments/assets/8b71a1c3-13b3-4cd9-a04c-b38b86f6a8f5" />

```python
arr = np.array([[1, 2, 3, 4],
                [5, 6, 7, 8],
                [9, 10, 11, 12]])

print(arr[0:2, 1:3])

```
<img width="546" height="110" alt="image" src="https://github.com/user-attachments/assets/d9cefa24-11cf-4180-bb47-ea0c5b976ef2" />

here 0:2 is for arrays
so array index 0 is [1, 2,3,4]
array index 1 is [5,6,7,8]
array indes 2 is [9,10,11,12]
so if we exclude 2 (since end index cannot be included) we add arrays in index 0 and index 1

```python
arr = np.array([[1, 2, 3, 4],
                [5, 6, 7, 8],
                ])

print(arr[0:2, 1:3])

```

Index 1: 3 is for columns
 so index 0 is [[1],[5]]
Index 1 is [[2],[6]]
index 2 is [[3],[7]]
Index 3 is [[4],[6]]
Index 3 should be excluded since the last index is not included so the result should be
[[2,3],[6,7]]
<img width="1740" height="412" alt="image" src="https://github.com/user-attachments/assets/3dd963e0-5c07-4f74-bc6d-5e5908c6a878" />
<img width="1522" height="548" alt="image" src="https://github.com/user-attachments/assets/4ba46800-59c2-48c2-844c-d53e94b125a4" />

# Test 5
<img width="684" height="188" alt="image" src="https://github.com/user-attachments/assets/8cd208f7-4fb8-43da-81ef-95c4b0b1b4f4" />

```python
arr = np.array([[1, 2, 3, 4],
                [5, 6, 7, 8],
                [9, 10, 11, 12]])

print(arr[::2, ::2])
```

<img width="464" height="114" alt="image" src="https://github.com/user-attachments/assets/e16871cd-9d48-49c8-ba12-cc2dd11cd4ef" />

The first index: ::2 is for arrays.
First : means all arrays since both side there is no number.
The next : to specify step--2 steps
So Index 0: [1, 2,3,,4]
Index 1: [5,6,7,8]
Index 2: [9,10,11,12]
so include index 0 
[step1: index 0 to index 1 and step 2: index 1 to 2]
so include index 2.
so based on the arrays
[[1,2,3,4],[9,10,11,12]]
the next index ::2 is for columns
so include index 0 & 2
then the answer is:
[[1,3],[9,11]]
