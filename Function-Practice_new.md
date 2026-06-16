[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

```python
def my_func(*args,**kwargs):
  a=[]
  b={}
  for val in args:
    a.append(val)
  for key, val in kwargs.items():
    b.update({key:val})
  return a,b

baloon=my_func("dog", "cat", "bird", pet1="dog", pet2="cat", pet3="bird")
print(baloon)
print(baloon[0])
print(baloon[1])
print(baloon[1]["pet1"])
print(baloon[1]["pet2"])
print(baloon[1]["pet3"])
```

<img width="1458" height="944" alt="image" src="https://github.com/user-attachments/assets/24914c4b-a345-4fb3-bc0e-ee85962f9c0a" />

# Explanation: above code: start
<img width="1488" height="792" alt="image" src="https://github.com/user-attachments/assets/ea8efc86-5f02-4c62-8322-4223d125fd6f" />
<img width="1680" height="774" alt="image" src="https://github.com/user-attachments/assets/29b45a02-813f-4e66-bc73-a2f8c56606bf" />
<img width="1694" height="954" alt="image" src="https://github.com/user-attachments/assets/c14e6662-1867-41f6-aa1b-041c1d3ef68b" />
<img width="1602" height="970" alt="image" src="https://github.com/user-attachments/assets/f1b30ff9-ea94-4c2e-9d70-d9427ffc4582" />
<img width="1606" height="842" alt="image" src="https://github.com/user-attachments/assets/95d4f2a0-d508-4f39-8c79-d21b7c04dbde" />

aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
<img width="1190" height="926" alt="image" src="https://github.com/user-attachments/assets/daf8f932-312b-4500-a49d-b92d30c69229" />
<img width="1602" height="844" alt="image" src="https://github.com/user-attachments/assets/91b5a0c4-476f-48be-b250-0d24875f834d" />
<img width="1558" height="948" alt="image" src="https://github.com/user-attachments/assets/f9bb3093-44a2-40a8-9d09-6bc7b68930bb" />
<img width="1684" height="646" alt="image" src="https://github.com/user-attachments/assets/d63dcd21-dbb8-45d3-bd68-bacba1dee7c5" />
<img width="1592" height="456" alt="image" src="https://github.com/user-attachments/assets/e2b05377-9f00-4601-8100-d803f300f83f" />
<img width="1520" height="984" alt="image" src="https://github.com/user-attachments/assets/35d85463-7c35-4fec-b597-49511a4f5ae4" />
<img width="1692" height="820" alt="image" src="https://github.com/user-attachments/assets/66801407-3be8-4604-aaa5-508e25eca6c2" />
<img width="1652" height="380" alt="image" src="https://github.com/user-attachments/assets/b9cca10d-5741-4c65-9a3c-8471ea82ddc3" />

# Explanation: above code: end 