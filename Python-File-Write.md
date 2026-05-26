Source: https://www.w3schools.com/python/python_file_write.asp
<img width="1360" height="838" alt="image" src="https://github.com/user-attachments/assets/31c2a81e-5911-49b7-985a-73c25ad97858" />

```python
with open("demofile.txt", "a") as f:
  f.write("Now the file has more content!")

#open and read the file after the appending:
with open("demofile.txt") as f:
  print(f.read())
```
<img width="1858" height="344" alt="image" src="https://github.com/user-attachments/assets/5939fdc4-5afa-4f78-a9cc-6a586d08f1e3" />

# Overwrite Existing Content
<img width="1002" height="426" alt="image" src="https://github.com/user-attachments/assets/c963253d-6e87-4d8c-aaa8-8f9c21c66da5" />

```python
with open("demofile.txt", "w") as f:
  f.write("Woops! I have deleted the content!")

#open and read the file after the overwriting:
with open("demofile.txt") as f:
  print(f.read())
```
<img width="1988" height="358" alt="image" src="https://github.com/user-attachments/assets/95a399e2-773b-4281-a8e2-30bb57644136" />

# Create a new file
<img width="1646" height="830" alt="image" src="https://github.com/user-attachments/assets/adef40ac-e19a-4574-8041-6872a0a1022b" />

```python
#This will create a new file:

f = open("myfile.txt", "x")

#If the file already exist, an error will be raised.

```
<img width="946" height="334" alt="image" src="https://github.com/user-attachments/assets/368e4a1c-d2db-4a8b-afc1-9d744b203f7a" />
