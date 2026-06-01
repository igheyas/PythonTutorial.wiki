Source: https://www.w3schools.com/python/python_dsa_quicksort.asp
<img width="2030" height="1006" alt="image" src="https://github.com/user-attachments/assets/4ba13258-59a9-4c2e-83f4-39319e36e72d" />
<img width="2046" height="892" alt="image" src="https://github.com/user-attachments/assets/2186e49c-5096-4fdf-abc7-1c7ebdfda876" />
<img width="1762" height="820" alt="image" src="https://github.com/user-attachments/assets/37d843e8-8092-4491-a94a-13c3251e75de" />
<img width="1778" height="1028" alt="image" src="https://github.com/user-attachments/assets/4e614c34-a089-4726-9eaf-e2ea2a2b4b51" />
<img width="1356" height="508" alt="image" src="https://github.com/user-attachments/assets/893e753c-79a5-44d1-943f-87f52f4bc6bf" />

#Implement Quicksort in Python
<img width="2048" height="836" alt="image" src="https://github.com/user-attachments/assets/5dc389f8-5897-4bd5-834a-2b1017bae03e" />

```python
def partition(array, low, high):
  pivot = array[high]
  i = low - 1

  for j in range(low, high):
     if array[j] <= pivot:
       i += 1
       array[i], array[j] = array[j], array[i]

  array[i+1], array[high] = array[high], array[i+1]
  return i+1

def quicksort(array, low=0, high=None):
  if high is None:
    high = len(array) - 1

  if low < high:
    pivot_index = partition(array, low, high)
    quicksort(array, low, pivot_index-1)
    quicksort(array, pivot_index+1, high)

mylist = [64, 34, 25, 5, 22, 11, 90, 12]
quicksort(mylist)
print(mylist)

```
<img width="2224" height="888" alt="image" src="https://github.com/user-attachments/assets/627b150d-a6d7-4777-8a60-1a0f4d2c993f" />

# Explanation of the above code: Start
<img width="1614" height="886" alt="image" src="https://github.com/user-attachments/assets/b8b3e2e4-3f00-4dbd-8430-73530d091df4" />
<img width="1604" height="894" alt="image" src="https://github.com/user-attachments/assets/683b9d1d-6841-41ac-9aed-7ffd352bed70" />
<img width="1798" height="702" alt="image" src="https://github.com/user-attachments/assets/ed4b7749-3a89-40a3-ab30-44d655e32d36" />


# Explanation of the above code: End