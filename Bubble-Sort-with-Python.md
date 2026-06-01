Source: https://www.w3schools.com/python/python_dsa_bubblesort.asp
<img width="2008" height="1212" alt="image" src="https://github.com/user-attachments/assets/9cb7e92d-df07-429f-9555-65b879f15354" />
<img width="1468" height="416" alt="image" src="https://github.com/user-attachments/assets/fae17bc7-a728-444a-ac74-f2eb878fc58d" />
<img width="2002" height="878" alt="image" src="https://github.com/user-attachments/assets/365f44e9-bc54-4adf-adf7-bcfcff58114c" />
<img width="1210" height="1074" alt="image" src="https://github.com/user-attachments/assets/f9525c68-5e81-411a-b48a-f71fb715afaa" />
<img width="978" height="388" alt="image" src="https://github.com/user-attachments/assets/679e1e82-511e-49eb-86f3-8be9b15b6e83" />

# Implement Bubble Sort in Python
<img width="2056" height="684" alt="image" src="https://github.com/user-attachments/assets/941b4f31-ad17-4a36-a53a-b118fb99df6b" />

```python
mylist = [64, 34, 25, 12, 22, 11, 90, 5]

n = len(mylist)
for i in range(n-1):
  for j in range(n-i-1):
    if mylist[j] > mylist[j+1]:
      mylist[j], mylist[j+1] = mylist[j+1], mylist[j]

print(mylist)

```
<img width="2014" height="520" alt="image" src="https://github.com/user-attachments/assets/f14229b1-05f8-4479-8465-f0cfe8dc5450" />

# Explanation of the above code: Start
<img width="1882" height="842" alt="image" src="https://github.com/user-attachments/assets/0c41b28c-d5c5-4722-90a9-3a167b0cc668" />
<img width="1142" height="656" alt="image" src="https://github.com/user-attachments/assets/944b7c61-7525-4cbc-a5b9-92e31c96836e" />
<img width="1252" height="756" alt="image" src="https://github.com/user-attachments/assets/999c67a5-c215-4bb4-a9bb-57d8ba417d07" />
<img width="1196" height="624" alt="image" src="https://github.com/user-attachments/assets/6a2970f7-13cc-4648-bca2-133eab9cf3fd" />
<img width="1424" height="716" alt="image" src="https://github.com/user-attachments/assets/003538a7-1094-441e-9b98-71f0393e18b4" />
<img width="1296" height="822" alt="image" src="https://github.com/user-attachments/assets/e88bc498-8e58-4fa6-adb3-a29485e62a7c" />
<img width="1242" height="724" alt="image" src="https://github.com/user-attachments/assets/045e4a57-65f5-4311-bba2-708d2ef3eab4" />
<img width="1512" height="1216" alt="image" src="https://github.com/user-attachments/assets/92e9fc40-0d48-495e-80bd-5b2e6411cda2" />
<img width="1254" height="1048" alt="image" src="https://github.com/user-attachments/assets/b10724f9-29e2-4343-997d-5eebe63ca3c6" />

<img width="1142" height="664" alt="image" src="https://github.com/user-attachments/assets/6c28518a-00d6-4b64-99ca-1709535df16b" />
<img width="1354" height="1194" alt="image" src="https://github.com/user-attachments/assets/46afd7d1-0ed9-4bbc-83d1-a39f80abaf01" />
<img width="1002" height="1118" alt="image" src="https://github.com/user-attachments/assets/996fdf08-cdb8-4297-aa50-8ff687a15b38" />
<img width="1214" height="1102" alt="image" src="https://github.com/user-attachments/assets/cf830c3f-ddba-43ce-8238-aa45950842bb" />
<img width="830" height="902" alt="image" src="https://github.com/user-attachments/assets/a94f45a0-9c8d-4ecc-a060-83c27d076723" />
<img width="1378" height="1142" alt="image" src="https://github.com/user-attachments/assets/5fb86878-96e1-4936-9615-bbce946446ed" />
<img width="896" height="938" alt="image" src="https://github.com/user-attachments/assets/62f57f06-85c2-4945-947c-6b8cc3d73cd4" />
<img width="1784" height="654" alt="image" src="https://github.com/user-attachments/assets/bdecb4a3-e9f6-4c5d-83d8-0ee6e021d02e" />
<img width="1928" height="1022" alt="image" src="https://github.com/user-attachments/assets/56d1ec80-aa36-4ba4-8694-a54eb5719660" />
<img width="1740" height="742" alt="image" src="https://github.com/user-attachments/assets/9cfa564f-b19b-4101-8f1a-e93fb5e5817a" />
<img width="1252" height="966" alt="image" src="https://github.com/user-attachments/assets/17e95512-392f-4250-a7dc-5cf6d8b93a48" />
<img width="1400" height="810" alt="image" src="https://github.com/user-attachments/assets/0ea53edb-3772-4467-95c9-8a774ea7678f" />
<img width="1166" height="1036" alt="image" src="https://github.com/user-attachments/assets/4e0b52fd-76af-4c5d-b945-9d38f24764e5" />
<img width="1438" height="900" alt="image" src="https://github.com/user-attachments/assets/424486ed-ad43-45dd-a118-e8308d105913" />
<img width="1182" height="1250" alt="image" src="https://github.com/user-attachments/assets/f08b5ec1-31aa-4b35-86e6-42e54e1acea8" />
<img width="1822" height="994" alt="image" src="https://github.com/user-attachments/assets/1b7357c5-9542-41d1-91ab-52079e861f3a" />
<img width="908" height="600" alt="image" src="https://github.com/user-attachments/assets/f9f2e95c-2e62-48da-be89-7e8410c70253" />

# Explanation of the above code: End

# Bubble Sort Improvement
<img width="2066" height="928" alt="image" src="https://github.com/user-attachments/assets/4176bb70-42bb-4de6-b297-66b29d6636b8" />

```python
mylist = [7, 3, 9, 12, 11]

n = len(mylist)
for i in range(n-1):
  swapped = False
  for j in range(n-i-1):
    if mylist[j] > mylist[j+1]:
      mylist[j], mylist[j+1] = mylist[j+1], mylist[j]
      swapped = True
  if not swapped:
    break

print(mylist)

```
<img width="1568" height="552" alt="image" src="https://github.com/user-attachments/assets/e1d62bf8-0c98-47b3-9dd8-0ddab6878e26" />

[My note: inner loop complete one iteration of swapping each overlapping adjacent pairs and outer loop for multiple iterations. 
