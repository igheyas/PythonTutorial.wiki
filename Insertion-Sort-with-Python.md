Source: https://www.w3schools.com/python/python_dsa_insertionsort.asp
<img width="1996" height="1056" alt="image" src="https://github.com/user-attachments/assets/c9b7eb36-a84f-4c56-9075-fc94a1ca1140" />
<img width="1460" height="354" alt="image" src="https://github.com/user-attachments/assets/49bf84e4-252c-4825-9d0b-7d03040fb375" />

# Manual Run Through
<img width="2064" height="1156" alt="image" src="https://github.com/user-attachments/assets/d0bc18d7-09f8-4cd3-bbe5-d8423217d373" />
<img width="1938" height="1292" alt="image" src="https://github.com/user-attachments/assets/a57bc2fd-5b31-41a7-9244-915cccc4b33a" />
<img width="780" height="268" alt="image" src="https://github.com/user-attachments/assets/876e5040-6036-478c-b60b-d989b55c550b" />

# Implement Insertion Sort in Python
<img width="2018" height="704" alt="image" src="https://github.com/user-attachments/assets/432721f6-9a92-4040-8864-0e8b48af4eb1" />

```python
mylist = [64, 34, 25, 12, 22, 11, 90, 5]

n = len(mylist)
for i in range(1,n):
  insert_index = i
  current_value = mylist.pop(i)
  for j in range(i-1, -1, -1):
    if mylist[j] > current_value:
      insert_index = j
  mylist.insert(insert_index, current_value)

print(mylist)

```
<img width="1782" height="428" alt="image" src="https://github.com/user-attachments/assets/1ff9179a-cefd-456d-b7cf-158e5229f4dc" />

# Explanation of the above code: start
<img width="1740" height="876" alt="image" src="https://github.com/user-attachments/assets/784e8dbd-735e-4ebb-ac35-c36a49002654" />

<img width="1728" height="652" alt="image" src="https://github.com/user-attachments/assets/9019c643-e203-487d-9284-fe2aeb689eae" />
<img width="1728" height="1180" alt="image" src="https://github.com/user-attachments/assets/3e1129b8-f692-43f0-ae29-c55655e5ab37" />
<img width="1670" height="832" alt="image" src="https://github.com/user-attachments/assets/8e39a3a4-54c4-4399-8b2c-90308eac3552" />
<img width="1794" height="882" alt="image" src="https://github.com/user-attachments/assets/7aad785c-0594-4905-95e0-8ad74561699e" />
<img width="1778" height="1146" alt="image" src="https://github.com/user-attachments/assets/89155af2-501d-466f-96b7-1c6800cd2902" />
<img width="1694" height="504" alt="image" src="https://github.com/user-attachments/assets/75a78683-af87-4e23-9a52-409da02d76ac" />
<img width="1900" height="998" alt="image" src="https://github.com/user-attachments/assets/16754341-7a85-45dc-a20e-77ada16845fd" />
<img width="1896" height="1124" alt="image" src="https://github.com/user-attachments/assets/9b6c8bda-c0a7-4417-a351-3548d34e0120" />
<img width="1670" height="974" alt="image" src="https://github.com/user-attachments/assets/a6919048-a5b3-4738-88fe-777e1eccdc6f" />
<img width="1646" height="554" alt="image" src="https://github.com/user-attachments/assets/e984a39f-4c8e-4c40-80ea-87f1fbc5ce28" />
<img width="1680" height="644" alt="image" src="https://github.com/user-attachments/assets/26c1e10b-0ad4-4852-8ed0-06eb5a83d992" />
<img width="1748" height="1206" alt="image" src="https://github.com/user-attachments/assets/91f79bfd-65a9-449d-b121-6e61a4f50c69" />
<img width="1716" height="1052" alt="image" src="https://github.com/user-attachments/assets/6b5a5e04-82b0-43c4-a600-be03e7b3cbd2" />
<img width="1698" height="1116" alt="image" src="https://github.com/user-attachments/assets/4fe61455-576e-4994-bc5e-f9c3abe92451" />
<img width="1594" height="900" alt="image" src="https://github.com/user-attachments/assets/c009531c-81f5-4597-9c90-5f49c2b0d398" />
<img width="1790" height="730" alt="image" src="https://github.com/user-attachments/assets/e8b39300-6d9b-48b3-9957-91829b7e8ad7" />
<img width="1986" height="1188" alt="image" src="https://github.com/user-attachments/assets/046f1640-36d2-4552-be9d-3b3a703e2ca1" />
<img width="1594" height="998" alt="image" src="https://github.com/user-attachments/assets/b9dead8b-6a10-42d7-8b31-db16e6079d1a" />
<img width="1650" height="1004" alt="image" src="https://github.com/user-attachments/assets/e46721a1-5e44-401a-a7f4-fc9c060af163" />
<img width="1888" height="664" alt="image" src="https://github.com/user-attachments/assets/e2535e53-9e86-4d86-893c-25a5ee425019" />
<img width="1362" height="770" alt="image" src="https://github.com/user-attachments/assets/2bcb05c5-c1d8-4e8d-86f4-36864d847324" />
<img width="1766" height="964" alt="image" src="https://github.com/user-attachments/assets/fb1735b0-8bf4-463d-a5ac-178b7295507d" />
<img width="1684" height="352" alt="image" src="https://github.com/user-attachments/assets/a0c6da4d-6c5b-46f1-bf17-78e2e239deff" />
<img width="1762" height="722" alt="image" src="https://github.com/user-attachments/assets/5ff945e2-8706-4699-94e4-bce548518c21" />
<img width="1928" height="1054" alt="image" src="https://github.com/user-attachments/assets/6f97d1cf-824a-4068-91df-223adafdfaaa" />
<img width="1734" height="890" alt="image" src="https://github.com/user-attachments/assets/b7f9f45f-9ea4-4f3a-9591-3e428900349b" />
<img width="1658" height="666" alt="image" src="https://github.com/user-attachments/assets/04189505-ac1f-4d96-8559-dd3e1b603b54" />

# Explanation of the above code: end

# Insertion Sort Improvement
<img width="1986" height="912" alt="image" src="https://github.com/user-attachments/assets/df5f1afd-56f5-4633-a789-e82add824b12" />
<img width="2130" height="720" alt="image" src="https://github.com/user-attachments/assets/45eedcc3-27ff-494a-90d1-dfb85b5141a5" />

# Improved Solution
<img width="2034" height="1056" alt="image" src="https://github.com/user-attachments/assets/086b4f8d-873b-4890-9a34-36b6cf567bdd" />

```python
mylist = [64, 34, 25, 12, 22, 11, 90, 5]

n = len(mylist)
for i in range(1,n):
  insert_index = i
  current_value = mylist[i]
  for j in range(i-1, -1, -1):
     if mylist[j] > current_value:
       mylist[j+1] = mylist[j]
       insert_index = j
     else:
       break
  mylist[insert_index] = current_value

print(mylist)
```
<img width="1788" height="656" alt="image" src="https://github.com/user-attachments/assets/36eaf653-fa3e-4106-a7b0-e05e1385ad22" />

# Explanation of the above code: Start
<img width="1850" height="998" alt="image" src="https://github.com/user-attachments/assets/1009d541-fce3-433b-bf32-a8e777848f12" />
<img width="2106" height="818" alt="image" src="https://github.com/user-attachments/assets/bc72c44b-367e-4cf0-b8e5-2ce76bb7f8de" />
<img width="1700" height="884" alt="image" src="https://github.com/user-attachments/assets/dddfbc28-04d2-4a51-81c6-1e2520718e03" />
<img width="1830" height="822" alt="image" src="https://github.com/user-attachments/assets/e9234567-1097-4fb4-a552-f872c6154e08" />
<img width="1132" height="394" alt="image" src="https://github.com/user-attachments/assets/3d445b53-ab0b-42c6-93d7-a583a6d1b718" />

<img width="1654" height="806" alt="image" src="https://github.com/user-attachments/assets/031bec31-9b2a-4fdb-ac23-21dd10b7c4e7" />
<img width="1866" height="888" alt="image" src="https://github.com/user-attachments/assets/9eb191db-9ead-4087-a273-6955c398cb22" />
<img width="1672" height="716" alt="image" src="https://github.com/user-attachments/assets/bd070ef4-8307-43eb-a83c-8d3ccdd4cfa4" />
<img width="1650" height="490" alt="image" src="https://github.com/user-attachments/assets/6594efcf-1f08-4d11-8ba5-f13fa3b174ae" />

# Explanation of the above code: End
<img width="1968" height="214" alt="image" src="https://github.com/user-attachments/assets/c89ecfd1-ce8c-4465-a0bf-b955b28e493d" />

#Insertion Sort Time Complexity
<img width="1616" height="1104" alt="image" src="https://github.com/user-attachments/assets/e4cc1da6-bd13-4bb5-acd2-09a7e95578b4" />
<img width="1270" height="192" alt="image" src="https://github.com/user-attachments/assets/af17ab5e-4f5c-4226-b838-e596e1911507" />
