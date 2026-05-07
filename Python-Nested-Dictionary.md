Source:https://www.w3schools.com/python/python_dictionaries_nested.asp
<img width="1436" height="788" alt="image" src="https://github.com/user-attachments/assets/ebfd3743-83cc-4c24-95ab-a72267ad383d" />

```python
myfamily = {
  "child1" : {
    "name" : "Emil",
    "year" : 2004
  },
  "child2" : {
    "name" : "Tobias",
    "year" : 2007
  },
  "child3" : {
    "name" : "Linus",
    "year" : 2011
  }
}
print(myfamily)
```
<img width="1928" height="626" alt="image" src="https://github.com/user-attachments/assets/fe7e41fe-77dc-44ff-83af-4136711240b5" />
<img width="1562" height="350" alt="image" src="https://github.com/user-attachments/assets/1502511a-ace6-4725-ba27-e54c11604340" />

```python
child1 = {
  "name" : "Emil",
  "year" : 2004
}
child2 = {
  "name" : "Tobias",
  "year" : 2007
}
child3 = {
  "name" : "Linus",
  "year" : 2011
}

myfamily = {
  "child1" : child1,
  "child2" : child2,
  "child3" : child3
}

print(myfamily)

```
<img width="2034" height="844" alt="image" src="https://github.com/user-attachments/assets/31e6bf9d-9717-47c0-92dc-566e4c152a64" />
<img width="1856" height="458" alt="image" src="https://github.com/user-attachments/assets/a56e25a9-be33-4f9f-b37f-afdbdeeebf1c" />

```python
print(myfamily["child2"]["name"])
```

```python
myfamily = {
  "child1" : {
    "name" : "Emil",
    "year" : 2004
  },
  "child2" : {
    "name" : "Tobias",
    "year" : 2007
  },
  "child3" : {
    "name" : "Linus",
    "year" : 2011
  }
}

print(myfamily["child2"]["name"])

```

<img width="712" height="678" alt="image" src="https://github.com/user-attachments/assets/c1cfeae0-43af-4bae-849b-434fee4aea61" />
<img width="1358" height="498" alt="image" src="https://github.com/user-attachments/assets/000edcf0-e6e5-4a3e-a238-825745452781" />

```python
myfamily = {
  "child1" : {
    "name" : "Emil",
    "year" : 2004
  },
  "child2" : {
    "name" : "Tobias",
    "year" : 2007
  },
  "child3" : {
    "name" : "Linus",
    "year" : 2011
  }
}

for x, obj in myfamily.items():
    print(x)
    
    for y in obj:
        print(y + ':', obj[y])

```
<img width="978" height="1020" alt="image" src="https://github.com/user-attachments/assets/9918a6ef-5b8d-4e05-a344-dc5ed06ee2d3" />
<img width="1496" height="798" alt="image" src="https://github.com/user-attachments/assets/ddff9f15-33de-4be9-9150-efae00d678ed" />
