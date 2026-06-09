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
<img width="1956" height="250" alt="image" src="https://github.com/user-attachments/assets/691ae582-5559-4e4e-845a-6d503232b7c6" />

# Implementing a Queue Class
<img width="1224" height="524" alt="image" src="https://github.com/user-attachments/assets/34772150-adaf-4aba-a089-4f79c45b1515" />

```python
class Queue:
  def __init__(self):
    self.queue = []
    
  def enqueue(self, element):
    self.queue.append(element)

  def dequeue(self):
    if self.isEmpty():
      return "Queue is empty"
    return self.queue.pop(0)

  def peek(self):
    if self.isEmpty():
      return "Queue is empty"
    return self.queue[0]

  def isEmpty(self):
    return len(self.queue) == 0

  def size(self):
    return len(self.queue)

# Create a queue
myQueue = Queue()

myQueue.enqueue('A')
myQueue.enqueue('B')
myQueue.enqueue('C')

print("Queue: ", myQueue.queue)
print("Peek: ", myQueue.peek())
print("Dequeue: ", myQueue.dequeue())
print("Queue after Dequeue: ", myQueue.queue)
print("isEmpty: ", myQueue.isEmpty())
print("Size: ", myQueue.size())
```
<img width="2078" height="1428" alt="image" src="https://github.com/user-attachments/assets/86d9f620-b4b6-4dad-b20d-6e414c89342e" />

# Queue Implementation using Linked Lists
<img width="1992" height="1222" alt="image" src="https://github.com/user-attachments/assets/d00b1c20-c349-4150-86b3-75b0fcfbbc94" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

class Queue:
  def __init__(self):
    self.front = None
    self.rear = None
    self.length = 0

  def enqueue(self, element):
    new_node = Node(element)
    if self.rear is None:
      self.front = self.rear = new_node
      self.length += 1
      return
    self.rear.next = new_node
    self.rear = new_node
    self.length += 1

  def dequeue(self):
    if self.isEmpty():
      return "Queue is empty"
    temp = self.front
    self.front = temp.next
    self.length -= 1
    if self.front is None:
      self.rear = None
    return temp.data

  def peek(self):
    if self.isEmpty():
      return "Queue is empty"
    return self.front.data

  def isEmpty(self):
    return self.length == 0

  def size(self):
    return self.length

  def printQueue(self):
    temp = self.front
    while temp:
      print(temp.data, end=" -> ")
      temp = temp.next
    print()

# Create a queue
myQueue = Queue()

myQueue.enqueue('A')
myQueue.enqueue('B')
myQueue.enqueue('C')

print("Queue: ", end="")
myQueue.printQueue()
print("Peek: ", myQueue.peek())
print("Dequeue: ", myQueue.dequeue())
print("Queue after Dequeue: ", end="")
myQueue.printQueue()
print("isEmpty: ", myQueue.isEmpty())
print("Size: ", myQueue.size())

```
<img width="754" height="456" alt="image" src="https://github.com/user-attachments/assets/f149680f-8913-4f8f-a974-ab280247e9f9" />
# Explanation of the above code: start
<img width="1626" height="802" alt="image" src="https://github.com/user-attachments/assets/003a232d-82dd-485a-a74f-3e323295b87e" />
<img width="1766" height="996" alt="image" src="https://github.com/user-attachments/assets/df8e3dbf-1e03-45bc-b4ce-6fe353e6c16a" />
<img width="1546" height="334" alt="image" src="https://github.com/user-attachments/assets/fd789937-5985-4394-8f0b-28d7a2735412" />
<img width="1644" height="1088" alt="image" src="https://github.com/user-attachments/assets/40284ff1-e831-47ef-9c78-5f326fb72209" />
<img width="1738" height="878" alt="image" src="https://github.com/user-attachments/assets/b3a6ce11-4db6-4376-a10d-ff79198f42c3" />
<img width="1564" height="1022" alt="image" src="https://github.com/user-attachments/assets/7e897595-411b-4e5d-af2f-5cc7e402a0a1" />
<img width="1604" height="722" alt="image" src="https://github.com/user-attachments/assets/5b109f4c-9e47-45c6-ba1c-df88906413a3" />
<img width="1530" height="778" alt="image" src="https://github.com/user-attachments/assets/1f442287-7ae0-4d9b-9c89-6541bea58961" />
<img width="1542" height="714" alt="image" src="https://github.com/user-attachments/assets/c58ac6bf-75f3-496f-acdb-07fe9e0f7934" />
<img width="1844" height="1196" alt="image" src="https://github.com/user-attachments/assets/3cb1c909-dcac-42f5-88ce-872e8b3ca5e5" />
<img width="1496" height="910" alt="image" src="https://github.com/user-attachments/assets/d9724623-b4aa-4a50-aab2-4c241156efda" />
<img width="1712" height="1220" alt="image" src="https://github.com/user-attachments/assets/714f5144-32b5-498f-a6d4-b5c4a45e46ae" />
<img width="1240" height="420" alt="image" src="https://github.com/user-attachments/assets/e5abe35b-d4c0-43d2-95b8-e16038e0e977" />
<img width="1386" height="1100" alt="image" src="https://github.com/user-attachments/assets/51c553c2-aaca-4760-846c-d1e53d6e3158" />
<img width="1230" height="864" alt="image" src="https://github.com/user-attachments/assets/00ce7f72-6371-4550-9a68-b0353d6f8392" />
<img width="1606" height="1000" alt="image" src="https://github.com/user-attachments/assets/99cfd088-f3ce-4fc9-8c3f-6f4d99bdebf7" />
<img width="1500" height="958" alt="image" src="https://github.com/user-attachments/assets/3b4db07a-7b92-4c81-84da-f84492f7b436" />

# Explanation of the above code: End
<img width="1902" height="618" alt="image" src="https://github.com/user-attachments/assets/c6b1a6a9-8b07-4187-b0e6-f5fa3265cb98" />
