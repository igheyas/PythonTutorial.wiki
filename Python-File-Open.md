Source: https://www.w3schools.com/python/python_file_open.asp
<img width="1866" height="1210" alt="image" src="https://github.com/user-attachments/assets/d63902b1-c51d-4651-aa25-a068dd1829b2" />
<img width="678" height="156" alt="image" src="https://github.com/user-attachments/assets/4ca09dc5-586a-4edb-91d4-adeca964c54f" />

```python
f = open("demofile.txt", "r")

print(f.read())
```
<img width="1908" height="316" alt="image" src="https://github.com/user-attachments/assets/a7aa8829-dcd8-48b5-a7bb-389836c10746" />
<img width="1632" height="384" alt="image" src="https://github.com/user-attachments/assets/842a8e9e-e09e-47ee-ab83-c62328b5ebc9" />

```python
f = open("D:\\myfiles\welcome.txt")
print(f.read())
```
<img width="2276" height="292" alt="image" src="https://github.com/user-attachments/assets/8a2cf5d6-628d-4a23-b31f-fbef3251d954" />
<img width="1774" height="844" alt="image" src="https://github.com/user-attachments/assets/21d29aa8-928e-4608-85a8-955f2aeedb2a" />
<img width="1588" height="864" alt="image" src="https://github.com/user-attachments/assets/a84388a4-fc0a-45d5-999c-5d273c82383c" />
<img width="1366" height="978" alt="image" src="https://github.com/user-attachments/assets/f3605cbe-0cf8-40d9-8608-42b426b64a94" />
<img width="1362" height="944" alt="image" src="https://github.com/user-attachments/assets/669809cf-8a26-4477-a2f0-7ff6050050a9" />
<img width="1290" height="850" alt="image" src="https://github.com/user-attachments/assets/01fad983-cef7-40c0-b8bb-f2642ccd483f" />
<img width="1728" height="1034" alt="image" src="https://github.com/user-attachments/assets/a4246f11-a447-40fc-8fcf-23e5ca29a7d3" />

# Using 'with' statement
<img width="1542" height="542" alt="image" src="https://github.com/user-attachments/assets/a5a375c4-52f6-4ab8-8645-1edc668cffb5" />

```python
with open("demofile.txt", "r") as f:
  print(f.read())

```
<img width="1948" height="328" alt="image" src="https://github.com/user-attachments/assets/eb0f116e-9fad-49c8-94a2-5a31e4e9aa43" />

<img width="1742" height="156" alt="image" src="https://github.com/user-attachments/assets/8c5d1507-0603-4e90-9e1d-bc14bab27f6f" />

# Close Files
<img width="1766" height="594" alt="image" src="https://github.com/user-attachments/assets/8e2bdf7c-d328-4aa2-b6fb-bd881b32f5be" />

```python
f = open("demofile.txt")
print(f.readline())
f.close()
```
<img width="1884" height="514" alt="image" src="https://github.com/user-attachments/assets/345f377a-51a5-4fd8-88f4-e3a79da81f69" />
<img width="1940" height="280" alt="image" src="https://github.com/user-attachments/assets/807ee62e-7321-4773-940b-bb8e9d718cb8" />

# read() vs readline
<img width="1626" height="1186" alt="image" src="https://github.com/user-attachments/assets/a726d4c9-bd81-45eb-9b2f-9fbf786349d2" />
<img width="1336" height="928" alt="image" src="https://github.com/user-attachments/assets/3a2d8d94-7e03-4f9b-ac0f-56b6e2aba110" />
<img width="1418" height="432" alt="image" src="https://github.com/user-attachments/assets/5b90ed7e-c96e-4fe0-876d-a1d846807fe4" />
<img width="1456" height="1184" alt="image" src="https://github.com/user-attachments/assets/be4e4b0f-7107-4a7d-91ae-e074dc2d55fd" />
<img width="1082" height="1032" alt="image" src="https://github.com/user-attachments/assets/d22d3c73-3a1c-454b-96c6-a03cfe9e0ecb" />
<img width="1220" height="1120" alt="image" src="https://github.com/user-attachments/assets/6f281089-73d0-4b4a-a6fc-8f4473b39308" />
<img width="1968" height="562" alt="image" src="https://github.com/user-attachments/assets/a0d61bb6-d3e4-4f5a-ae49-d2012ea5c266" />

```python
with open("demofile.txt", "r") as f:
  print(f.read(5))
```
<img width="1628" height="156" alt="image" src="https://github.com/user-attachments/assets/765a6238-564d-4867-9a24-f77012752e7e" />

# Readlines()
<img width="1170" height="498" alt="image" src="https://github.com/user-attachments/assets/e9710978-8475-4414-901f-752d51ff4490" />

```python
Read one line of the file:

with open("demofile.txt") as f:
  print(f.readline())
```
<img width="1890" height="256" alt="image" src="https://github.com/user-attachments/assets/ae1fdd5a-65ce-4163-a4fd-ac17f915fa85" />
<img width="1234" height="378" alt="image" src="https://github.com/user-attachments/assets/199162eb-a5e8-403e-9a8c-02e1e1a529e9" />

```python
with open("demofile.txt") as f:
  print(f.readline())
  print(f.readline())
```
<img width="2150" height="390" alt="image" src="https://github.com/user-attachments/assets/1f451e47-528e-4754-9755-3134036130ed" />
<img width="1746" height="400" alt="image" src="https://github.com/user-attachments/assets/2d828abb-9d9f-4144-872e-c512b810d330" />

```python
with open("demofile.txt") as f:
  for x in f:
    print(x)
```
<img width="1914" height="492" alt="image" src="https://github.com/user-attachments/assets/0c38b90b-3036-4f66-ae09-d79a442dc548" />
