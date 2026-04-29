Source:https://www.w3schools.com/python/pandas/pandas_json.asp
<img width="1942" height="882" alt="image" src="https://github.com/user-attachments/assets/49ada3f4-6857-451b-a89a-b093c2132d6e" />

```python
import pandas as pd

df = pd.read_json('data.json')

print(df.to_string()) 
```
<img width="940" height="192" alt="image" src="https://github.com/user-attachments/assets/40b6ea7a-59af-4ae4-9d09-73dbb6544618" />
<img width="2226" height="1118" alt="image" src="https://github.com/user-attachments/assets/6632070a-79bb-4912-ae05-b7e0abec8d78" />

<img width="1852" height="858" alt="image" src="https://github.com/user-attachments/assets/92973007-9368-4394-96fb-256fb606c972" />

```python
import pandas as pd

data = {
  "Duration":{
    "0":60,
    "1":60,
    "2":60,
    "3":45,
    "4":45,
    "5":60
  },
  "Pulse":{
    "0":110,
    "1":117,
    "2":103,
    "3":109,
    "4":117,
    "5":102
  },
  "Maxpulse":{
    "0":130,
    "1":145,
    "2":135,
    "3":175,
    "4":148,
    "5":127
  },
  "Calories":{
    "0":409,
    "1":479,
    "2":340,
    "3":282,
    "4":406,
    "5":300
  }
}

df = pd.DataFrame(data)

print(df) 
```
# Result:
<img width="2264" height="1406" alt="image" src="https://github.com/user-attachments/assets/69883cd0-2c3c-4be8-adfc-06355b9369bb" />
