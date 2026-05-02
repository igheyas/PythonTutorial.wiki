Source:https://www.w3schools.com/python/pandas/pandas_cleaning_wrong_data.asp
<img width="1798" height="628" alt="image" src="https://github.com/user-attachments/assets/68106aca-337d-475c-ae42-8f9954b02f39" />
<img width="1414" height="1264" alt="image" src="https://github.com/user-attachments/assets/d8b610ed-42a0-42a8-a1b1-d850ca79ebed" />
<img width="816" height="154" alt="image" src="https://github.com/user-attachments/assets/8df8f552-01d7-47f4-8cd1-b2d78ba0c267" />
<img width="1496" height="446" alt="image" src="https://github.com/user-attachments/assets/f42e39aa-a224-4290-a931-7481aae0c340" />

```python
df.loc[7, 'Duration'] = 45
```
<img width="2086" height="1230" alt="image" src="https://github.com/user-attachments/assets/5bdc0af6-217b-48f2-9970-86dcc35dd463" />
<img width="1752" height="424" alt="image" src="https://github.com/user-attachments/assets/f44876ed-50a3-4fa8-8bd5-fd2b6785d869" />

```python
for x in df.index:
  if df.loc[x, "Duration"] > 120:
    df.loc[x, "Duration"] = 120
```
<img width="2124" height="1266" alt="image" src="https://github.com/user-attachments/assets/c53a7595-c522-4899-a7fa-b118bc22eea5" />
<img width="1646" height="426" alt="image" src="https://github.com/user-attachments/assets/d1df6a44-0435-4e49-bb4e-e0f64be33b63" />

```python
for x in df.index:
  if df.loc[x, "Duration"] > 120:
    df.drop(x, inplace = True)
```
<img width="2306" height="1210" alt="image" src="https://github.com/user-attachments/assets/d24c613c-db9d-4ca2-8672-74f2d443f835" />
