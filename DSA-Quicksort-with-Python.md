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
<img width="1682" height="1158" alt="image" src="https://github.com/user-attachments/assets/22b1be78-5fe4-470b-87b4-b68dd01e0713" />
<img width="1684" height="686" alt="image" src="https://github.com/user-attachments/assets/65ee8871-0958-4e16-86ad-844ae6e4c598" />
<img width="1558" height="710" alt="image" src="https://github.com/user-attachments/assets/e03f0795-11a7-48bf-a869-850ba956a30b" />
<img width="1770" height="780" alt="image" src="https://github.com/user-attachments/assets/266e9e37-7e39-4d54-a693-5a31cdfc7113" />
<img width="1714" height="1164" alt="image" src="https://github.com/user-attachments/assets/e66535a3-dcb9-47fa-b5b7-48c55f3c6c41" />
<img width="1710" height="660" alt="image" src="https://github.com/user-attachments/assets/c226c863-15a6-4e6b-b392-c240de86d8fe" />
<img width="1718" height="830" alt="image" src="https://github.com/user-attachments/assets/e18e9473-6dd5-44be-be68-1d0118d9236e" />
<img width="1708" height="996" alt="image" src="https://github.com/user-attachments/assets/55239b50-31e3-44cc-98a8-86eab05f7205" />
<img width="1824" height="580" alt="image" src="https://github.com/user-attachments/assets/d003c621-98ad-4803-bf93-12afae217113" />
<img width="1942" height="854" alt="image" src="https://github.com/user-attachments/assets/0c51f60f-e657-494f-9341-181d49d1b803" />

<img width="1720" height="942" alt="image" src="https://github.com/user-attachments/assets/3d5bbf1d-1b24-4269-b8f5-e6c110eef1a8" />
<img width="1712" height="622" alt="image" src="https://github.com/user-attachments/assets/1d09c5c0-5e84-4cdd-93e8-ff97ca037956" />
<img width="1826" height="1340" alt="image" src="https://github.com/user-attachments/assets/eef3fe7c-0f7f-449d-bb38-1244fd61af77" />
<img width="1690" height="994" alt="image" src="https://github.com/user-attachments/assets/e5bc3f4e-a733-47ae-9e14-e2d0ef05664e" />
<img width="1628" height="698" alt="image" src="https://github.com/user-attachments/assets/54ced068-a73e-4966-91b5-1aa1b30430cb" />
<img width="1882" height="1032" alt="image" src="https://github.com/user-attachments/assets/41528e66-7b93-4b1b-9622-c9f37b67b1db" />
<img width="1748" height="960" alt="image" src="https://github.com/user-attachments/assets/e5401a00-f41d-4db4-8752-5b34111b7bbe" />
<img width="1686" height="860" alt="image" src="https://github.com/user-attachments/assets/ae2cb251-923c-4438-a324-2b7f1d4fe864" />
<img width="1772" height="374" alt="image" src="https://github.com/user-attachments/assets/5d65d0e8-475e-463e-80dc-ca684c0a3e02" />

# Explanation of the above code: End

# Quicksort Time Complexity
<img width="2054" height="1118" alt="image" src="https://github.com/user-attachments/assets/60910662-a6ba-43cb-ad20-73eff3120ab7" />
<img width="1972" height="206" alt="image" src="https://github.com/user-attachments/assets/c8ecddad-f6ef-4de0-a66f-e620cfa8150f" />
