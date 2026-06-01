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

# Explanation of the Bubble Sort Improvement Code: Start

[My note: inner loop complete one iteration of swapping each overlapping adjacent pairs and outer loop for multiple iterations.]
<img width="1818" height="1102" alt="image" src="https://github.com/user-attachments/assets/9fb33c4b-3256-4417-b910-ebdd783c61a0" />
 
<img width="1516" height="1010" alt="image" src="https://github.com/user-attachments/assets/3e480e6d-844b-423d-95ed-2a5d44243c6b" />
<img width="1156" height="924" alt="image" src="https://github.com/user-attachments/assets/f7c0f34a-e694-4c4b-9317-95427e17c838" />

<img width="1426" height="834" alt="image" src="https://github.com/user-attachments/assets/339b4e80-eff4-4a99-a1bf-329b28c6c73b" />
<img width="1482" height="690" alt="image" src="https://github.com/user-attachments/assets/cbe2c7e8-fb56-4fd9-b047-5de32c3c8c99" />
<img width="1534" height="678" alt="image" src="https://github.com/user-attachments/assets/f580721a-269b-489c-973e-3b8beb02d318" />
<img width="1508" height="872" alt="image" src="https://github.com/user-attachments/assets/a5788af3-b8b1-44fe-8e8d-196fce7fb8ed" />
<img width="1612" height="700" alt="image" src="https://github.com/user-attachments/assets/36c66cd5-1c03-48c5-af1b-8adc40b7d4f7" />
<img width="1476" height="620" alt="image" src="https://github.com/user-attachments/assets/94f196f7-dc78-4a88-a88d-4e03a9d2ed63" />
<img width="1356" height="838" alt="image" src="https://github.com/user-attachments/assets/1b40f2b1-153d-4c15-99f2-309ffc554f7b" />
<img width="1324" height="924" alt="image" src="https://github.com/user-attachments/assets/61b6887f-d429-4909-b69c-18d7424ede65" />
<img width="1192" height="712" alt="image" src="https://github.com/user-attachments/assets/81d8281e-0e52-48b1-83bb-b5a8e77a0dc1" />
<img width="1234" height="690" alt="image" src="https://github.com/user-attachments/assets/e4ced5e2-3380-4b70-aafe-2bd934482277" />
<img width="1212" height="1066" alt="image" src="https://github.com/user-attachments/assets/457510e2-c6fe-4861-b0d2-92b5708dae30" />
<img width="1238" height="902" alt="image" src="https://github.com/user-attachments/assets/ec27ec5d-a23f-491c-9b9b-0ceb3bf80a1c" />
<img width="1634" height="716" alt="image" src="https://github.com/user-attachments/assets/b7ac4d72-6eb9-439e-af34-4f4170a57dc1" />
<img width="1354" height="454" alt="image" src="https://github.com/user-attachments/assets/e17e154d-7c92-4b27-bead-deaff45f06de" />
<img width="1742" height="680" alt="image" src="https://github.com/user-attachments/assets/166106dc-0fa8-48a7-8e50-f03ffd89412d" />
<img width="1514" height="906" alt="image" src="https://github.com/user-attachments/assets/33b59d44-8ceb-46ef-839c-f95cdcf01ca5" />
<img width="1530" height="454" alt="image" src="https://github.com/user-attachments/assets/57bc199a-4eb0-4807-b8a6-5be55364f50d" />
<img width="1396" height="708" alt="image" src="https://github.com/user-attachments/assets/aa88198a-7406-43b4-8258-0923c184e656" />
<img width="1752" height="936" alt="image" src="https://github.com/user-attachments/assets/7a9d74f1-6270-4c59-8450-112e31d69c3b" />
<img width="1794" height="896" alt="image" src="https://github.com/user-attachments/assets/f18a757f-e897-4f06-b0b3-793774127ffd" />
<img width="1448" height="708" alt="image" src="https://github.com/user-attachments/assets/9c8f13e5-2264-4da7-bba5-69a2e768c21d" />
<img width="1596" height="534" alt="image" src="https://github.com/user-attachments/assets/0266ef0a-fb48-420f-b106-bd8a5d856bc5" />
<img width="1286" height="878" alt="image" src="https://github.com/user-attachments/assets/a9345af7-cacc-4f90-be75-5b4c3d3c16c3" />
<img width="1546" height="814" alt="image" src="https://github.com/user-attachments/assets/10f13216-e138-4625-8b1b-436edf794451" />

# Explanation of the Bubble Sort Improvement Code: End

# Bubble Sort Time Complexity
<img width="2048" height="1222" alt="image" src="https://github.com/user-attachments/assets/c62db04d-654d-47ed-b011-af488fe0eaaf" />
