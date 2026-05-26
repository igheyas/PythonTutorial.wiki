Source: https://www.w3schools.com/python/python_file_remove.asp
<img width="1426" height="866" alt="image" src="https://github.com/user-attachments/assets/ae383216-6d19-46ec-a5f2-e060e31fb5fd" />
<img width="1820" height="968" alt="image" src="https://github.com/user-attachments/assets/dd1008fc-d30d-4b0a-b18c-3dbb78d398b6" />
<img width="1804" height="928" alt="image" src="https://github.com/user-attachments/assets/17b70915-fbcc-49b1-bf34-955011220e9a" />
<img width="1640" height="1034" alt="image" src="https://github.com/user-attachments/assets/f12e93b3-36fe-4f13-9e55-997f5144d6a4" />
<img width="1496" height="956" alt="image" src="https://github.com/user-attachments/assets/27935266-43ef-4b85-8f44-a2bc967ac150" />
<img width="1698" height="620" alt="image" src="https://github.com/user-attachments/assets/62e73860-ea19-4867-a08a-2cca9eb944ce" />

# Check if File exists

<img width="1458" height="432" alt="image" src="https://github.com/user-attachments/assets/457e2f11-72fe-4d04-a9e7-fae8c547c50d" />

```python
import os
if os.path.exists("demofile.txt"):
  os.remove("demofile.txt")
else:
  print("The file does not exist")
```
# Delete Folder

<img width="1266" height="748" alt="image" src="https://github.com/user-attachments/assets/ca3441c7-be59-48bc-8e66-ef0469fff40d" />

```python
import os
os.rmdir("myfolder")
```