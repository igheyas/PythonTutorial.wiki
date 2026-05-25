Source: https://www.w3schools.com/python/python_dsa_queues.asp
<img width="1672" height="1312" alt="image" src="https://github.com/user-attachments/assets/4a0e5ca9-9d6b-47c2-afbd-06b7e18e7979" />
<img width="1910" height="400" alt="image" src="https://github.com/user-attachments/assets/697536ec-2204-46b1-8d68-100082724198" />
<img width="1964" height="736" alt="image" src="https://github.com/user-attachments/assets/1c99d559-ce95-4864-abca-66e74cac1401" />
<img width="652" height="242" alt="image" src="https://github.com/user-attachments/assets/2be0e640-fc20-4f67-a7eb-ee9ff43218b1" />

```python
queue = []

# Enqueue
queue.append('A')
queue.append('B')
queue.append('C')
print("Queue: ", queue)

# Peek
frontElement = queue[0]
print("Peek: ", frontElement)

# Dequeue
poppedElement = queue.pop(0)
print("Dequeue: ", poppedElement)

print("Queue after Dequeue: ", queue)

# isEmpty
isEmpty = not bool(queue)
print("isEmpty: ", isEmpty)

# Size
print("Size: ", len(queue))
```
<img width="1924" height="1190" alt="image" src="https://github.com/user-attachments/assets/9386325b-615a-4007-92de-059eddb5ead7" />
