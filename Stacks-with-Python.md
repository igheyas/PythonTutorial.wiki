Source:https://www.w3schools.com/python/python_dsa_stacks.asp
<img width="1732" height="586" alt="image" src="https://github.com/user-attachments/assets/98e31898-846e-4e84-adb3-acffd327ad2d" />
<img width="1898" height="1168" alt="image" src="https://github.com/user-attachments/assets/3f28de22-447e-41cb-90db-d883e182e0bf" />
<img width="1982" height="938" alt="image" src="https://github.com/user-attachments/assets/b5d8f024-a560-492e-b23a-da5880cf0a8f" />

```python
stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)
```
<img width="560" height="340" alt="image" src="https://github.com/user-attachments/assets/dc10787d-bb79-46d7-86fa-4f59aba8f83a" />

```python
stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)

# Peek
topElement = stack[-1]
print("Peek: ", topElement)

```
<img width="586" height="554" alt="image" src="https://github.com/user-attachments/assets/5d4b8e65-81fc-48c5-af26-383df188e1c2" />
<img width="636" height="542" alt="image" src="https://github.com/user-attachments/assets/1d4dbea4-cbd2-4f40-8361-ad5a22228dcd" />

```python
stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)

# Peek
topElement = stack[1]
print("Peek: ", topElement)

# Pop
poppedElement = stack.pop()
print("Pop: ", poppedElement)
print(stack)

```
<img width="854" height="790" alt="image" src="https://github.com/user-attachments/assets/20aa4f40-6f69-412a-8f90-bc461be0dedd" />

```python
stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)

# Peek
topElement = stack[1]
print("Peek: ", topElement)

# Pop
poppedElement = stack.pop()
print("Pop: ", poppedElement)

# Stack after Pop
print("Stack after Pop: ", stack)

```
<img width="900" height="858" alt="image" src="https://github.com/user-attachments/assets/4c559ae8-fa8f-4439-b9cb-78f275756dde" />

```python
stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)

# Peek
topElement = stack[1]
print("Peek: ", topElement)

# Pop
poppedElement = stack.pop()
print("Pop: ", poppedElement)

# Stack after Pop
print("Stack after Pop: ", stack)


# isEmpty
isEmpty = not bool(stack)
print("isEmpty: ", isEmpty)

```
<img width="814" height="1068" alt="image" src="https://github.com/user-attachments/assets/d95f5ef8-dcdf-4528-bdbb-91134c8cb191" />

```python
stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)

# Peek
topElement = stack[1]
print("Peek: ", topElement)

# Pop
poppedElement = stack.pop()
print("Pop: ", poppedElement)

# Stack after Pop
print("Stack after Pop: ", stack)


# isEmpty
isEmpty = not bool(stack)
print("isEmpty: ", isEmpty)

# Size
print("Size: ",len(stack))

```
<img width="982" height="1170" alt="image" src="https://github.com/user-attachments/assets/ee03037d-5a99-4193-91e6-4014185223d6" />

<img width="1836" height="418" alt="image" src="https://github.com/user-attachments/assets/8a628294-0518-4f26-ba8e-046a313b8c7f" />

```python
class Stack:
  def __init__(self):
    self.stack = []

  def push(self, element):
    self.stack.append(element)

  def pop(self):
    if self.isEmpty():
      return "Stack is empty"
    return self.stack.pop()

  def peek(self):
    if self.isEmpty():
      return "Stack is empty"
    return self.stack[-1]

  def isEmpty(self):
    return len(self.stack) == 0

  def size(self):
    return len(self.stack)

# Create a stack
myStack = Stack()

myStack.push('A')
myStack.push('B')
myStack.push('C')

print("Stack: ", myStack.stack)
print("Pop: ", myStack.pop())
print("Stack after Pop: ", myStack.stack)
print("Peek: ", myStack.peek())
print("isEmpty: ", myStack.isEmpty())
print("Size: ", myStack.size())

```
<img width="916" height="516" alt="image" src="https://github.com/user-attachments/assets/1dcf6d3d-1252-42ab-a0ba-a51eb4c7b18c" />
<img width="1904" height="638" alt="image" src="https://github.com/user-attachments/assets/78dd976d-a93c-48df-86c1-b6932b2cd621" />
<img width="2050" height="722" alt="image" src="https://github.com/user-attachments/assets/2300d3fd-e7bd-45bb-85c2-277839ef5f46" />

<img width="1662" height="472" alt="image" src="https://github.com/user-attachments/assets/4f535c47-83d9-474d-8325-1c646a22f6d6" />
<img width="900" height="658" alt="image" src="https://github.com/user-attachments/assets/b62eeaba-1a1f-40b3-a428-3d9aece3e07d" />
<img width="1238" height="642" alt="image" src="https://github.com/user-attachments/assets/fafffe1e-07b8-4fe0-b4a3-305ba7298bae" />
<img width="1418" height="898" alt="image" src="https://github.com/user-attachments/assets/68d5531d-b536-453a-8b45-2fdb05475659" />
<img width="1356" height="332" alt="image" src="https://github.com/user-attachments/assets/ea07e995-7deb-429f-962e-48f76f4485d2" />
<img width="962" height="944" alt="image" src="https://github.com/user-attachments/assets/3575658f-0ecf-4f0e-90cd-60c18529a676" />
<img width="1160" height="724" alt="image" src="https://github.com/user-attachments/assets/96e7ab10-2878-4c13-9479-a39e4319634e" />
<img width="1570" height="948" alt="image" src="https://github.com/user-attachments/assets/9c2e8145-e3a4-49c0-b4dc-0d65931d555b" />
<img width="942" height="500" alt="image" src="https://github.com/user-attachments/assets/b6cfa288-fa0d-4339-bcfe-0cdb081da8ef" />
<img width="880" height="764" alt="image" src="https://github.com/user-attachments/assets/57853410-4dba-4be2-952e-e4baa05a87f7" />
<img width="978" height="770" alt="image" src="https://github.com/user-attachments/assets/fa52f72a-f9e9-4775-9220-80b1d77c17b9" />
<img width="880" height="566" alt="image" src="https://github.com/user-attachments/assets/624763ac-be41-4d8a-8667-34d3619b1aeb" />
<img width="1014" height="482" alt="image" src="https://github.com/user-attachments/assets/4d0e25ec-70a7-4c2c-8b7e-6c92346db850" />
<img width="792" height="636" alt="image" src="https://github.com/user-attachments/assets/45802329-588e-49b5-9393-9c1cfe132f23" />
<img width="954" height="954" alt="image" src="https://github.com/user-attachments/assets/543f521f-a741-4565-b870-ee76be5f549f" />
<img width="1354" height="1100" alt="image" src="https://github.com/user-attachments/assets/414df610-de83-42c7-a334-35fb7ab8705c" />
<img width="1134" height="1116" alt="image" src="https://github.com/user-attachments/assets/7298859b-f03d-4046-8c70-a50486aad091" />
<img width="1324" height="1140" alt="image" src="https://github.com/user-attachments/assets/fdc63e9e-2fd8-4bba-98f4-785d156f6408" />
<img width="1258" height="978" alt="image" src="https://github.com/user-attachments/assets/1594c4e1-c356-40ae-a154-3d98bc84e500" />

# Stack Implementation using Linked Lists
<img width="1966" height="1016" alt="image" src="https://github.com/user-attachments/assets/82821e28-d934-4107-89d3-b74bbc7f9cf6" />
<img width="836" height="250" alt="image" src="https://github.com/user-attachments/assets/e28177dc-5186-4fc4-96bc-9c031d65a64b" />

```python
class Node:
  def __init__(self, value):
    self.value = value
    self.next = None

class Stack:
  def __init__(self):
    self.head = None
    self.size = 0

  def push(self, value):
    new_node = Node(value)
    if self.head:
      new_node.next = self.head
    self.head = new_node
    self.size += 1

  def pop(self):
    if self.isEmpty():
      return "Stack is empty"
    popped_node = self.head
    self.head = self.head.next
    self.size -= 1
    return popped_node.value

  def peek(self):
    if self.isEmpty():
      return "Stack is empty"
    return self.head.value

  def isEmpty(self):
    return self.size == 0

  def stackSize(self):
    return self.size

  def traverseAndPrint(self):
    currentNode = self.head
    while currentNode:
      print(currentNode.value, end=" -> ")
      currentNode = currentNode.next
    print()

myStack = Stack()
myStack.push('A')
myStack.push('B')
myStack.push('C')

print("LinkedList: ", end="")
myStack.traverseAndPrint()
print("Peek: ", myStack.peek())
print("Pop: ", myStack.pop())
print("LinkedList after Pop: ", end="")
myStack.traverseAndPrint()
print("isEmpty: ", myStack.isEmpty())
print("Size: ", myStack.stackSize())
```
# Teacher CP
<img width="1394" height="944" alt="image" src="https://github.com/user-attachments/assets/980f28db-e05c-4a5e-8765-abbd143ae366" />
<img width="1416" height="812" alt="image" src="https://github.com/user-attachments/assets/76afa583-82e7-49a5-a7a9-fc11e0edbf02" />
<img width="1550" height="1056" alt="image" src="https://github.com/user-attachments/assets/01627788-30a1-4582-b34a-48e2b4d2c13f" />
<img width="1486" height="862" alt="image" src="https://github.com/user-attachments/assets/6d9509f1-6755-4b0e-b380-beb7f0566b67" />
<img width="1300" height="760" alt="image" src="https://github.com/user-attachments/assets/d5286db0-1c60-4eab-abac-ccf582b25ceb" />
<img width="1090" height="1102" alt="image" src="https://github.com/user-attachments/assets/6806ff4c-6d5c-42f1-9bcc-e6ad1deaa1c7" />
<img width="1084" height="1094" alt="image" src="https://github.com/user-attachments/assets/bb13cd0b-14c6-4010-8f3c-af6fc934417d" />
<img width="1238" height="1104" alt="image" src="https://github.com/user-attachments/assets/7a1ce84e-2420-43df-97dc-eac7124eb301" />
<img width="1184" height="1160" alt="image" src="https://github.com/user-attachments/assets/35138620-0b5b-4ded-bb4a-1b62fee3aaa8" />
<img width="1660" height="988" alt="image" src="https://github.com/user-attachments/assets/28d48bd1-b5df-4b8f-a8e2-f16bd09a42f9" />
<img width="1204" height="948" alt="image" src="https://github.com/user-attachments/assets/4ae25436-24b6-4196-844b-04c603a93ef0" />
<img width="1210" height="1042" alt="image" src="https://github.com/user-attachments/assets/4e9b965d-b43b-477a-81b5-32822d896810" />
<img width="1540" height="796" alt="image" src="https://github.com/user-attachments/assets/5fe8d1aa-0359-41c3-8dcb-f217ad51296b" />

# Teacher: G
<img width="1772" height="1166" alt="image" src="https://github.com/user-attachments/assets/eb310330-786f-4faa-bdbe-9881717f19d0" />
<img width="1584" height="1038" alt="image" src="https://github.com/user-attachments/assets/850b9d72-4f5b-4f2c-a15f-33493a3a54c0" />
<img width="1656" height="1014" alt="image" src="https://github.com/user-attachments/assets/43d47571-100b-4e2b-916a-7439e933741b" />
<img width="1766" height="984" alt="image" src="https://github.com/user-attachments/assets/ac28866b-0747-483f-b00d-b0b84cf3d166" />
<img width="1610" height="1040" alt="image" src="https://github.com/user-attachments/assets/d63b09ca-07b8-4e00-b151-6428af8a0465" />
<img width="1662" height="932" alt="image" src="https://github.com/user-attachments/assets/42e2e1bc-4e29-41ef-8033-f1b9bc5ea0bc" />
<img width="1650" height="928" alt="image" src="https://github.com/user-attachments/assets/b4c33bd2-875d-42d4-ae5c-90208b8c78c1" />
<img width="1630" height="844" alt="image" src="https://github.com/user-attachments/assets/e5f9fd91-e82b-4d60-b65e-4ea3a153a52b" />
<img width="1668" height="1094" alt="image" src="https://github.com/user-attachments/assets/5e6a2a2b-8708-41a6-8563-be10595f3b9a" />
<img width="1718" height="904" alt="image" src="https://github.com/user-attachments/assets/dac869b4-c72f-4e6b-9a62-036534bd17f6" />
<img width="1676" height="1038" alt="image" src="https://github.com/user-attachments/assets/23d3c7e6-bb5b-4a9f-a81a-f29dab5c283e" />
<img width="1586" height="1062" alt="image" src="https://github.com/user-attachments/assets/9bb3bda5-c7bf-4acd-b983-451399e6af59" />
<img width="1638" height="1022" alt="image" src="https://github.com/user-attachments/assets/d949acc4-1a1f-4ee7-a191-1e10d8bdcb70" />
<img width="1816" height="972" alt="image" src="https://github.com/user-attachments/assets/13f8da8b-b0cc-4ad0-bc87-ac3dee7e0284" />
<img width="1370" height="642" alt="image" src="https://github.com/user-attachments/assets/56d61826-975a-405f-8108-9b97eab5d751" />
<img width="1636" height="222" alt="image" src="https://github.com/user-attachments/assets/fac96f0e-8855-4e9a-8f66-7257ef54f92f" />

# Teacher: CL
<img width="1544" height="1114" alt="image" src="https://github.com/user-attachments/assets/dc24d879-4f80-44f0-9adc-99050be3fba6" />
<img width="1314" height="940" alt="image" src="https://github.com/user-attachments/assets/d5b0735c-ca21-42f2-872f-035178d5f417" />
<img width="1388" height="970" alt="image" src="https://github.com/user-attachments/assets/a4e6fc09-3c7b-4d5f-b231-1c45bd8edc29" />
<img width="1330" height="986" alt="image" src="https://github.com/user-attachments/assets/e3a5464b-2fac-47c3-bb95-9c1748926ee9" />
<img width="752" height="346" alt="image" src="https://github.com/user-attachments/assets/ad06013c-ab3a-407d-8de9-60e04399da63" />
<img width="1156" height="994" alt="image" src="https://github.com/user-attachments/assets/1db16877-bed9-4e89-9e2d-134b856e1f0c" />
<img width="1432" height="544" alt="image" src="https://github.com/user-attachments/assets/89de4d33-3de5-4e39-bd1c-7382040237e1" />
<img width="536" height="122" alt="image" src="https://github.com/user-attachments/assets/de12594d-1080-4f5f-9062-5715471166dc" />

```python
myStack.push('A')   # Stack: A
myStack.push('B')   # Stack: B → A
myStack.push('C')   # Stack: C → B → A

myStack.traverseAndPrint()
→ LinkedList: C -> B -> A ->

myStack.peek()
→ Peek: C    # top value, not removed

myStack.pop()
→ Pop: C     # removes C

myStack.traverseAndPrint()
→ LinkedList after Pop: B -> A ->

myStack.isEmpty()
→ isEmpty: False    # still has B and A

myStack.stackSize()
→ Size: 2

```
<img width="1420" height="994" alt="image" src="https://github.com/user-attachments/assets/a4faa8b0-0d2e-40f2-b989-b19bc3641a7e" />

# Start of Tutorial
<img width="1870" height="1014" alt="image" src="https://github.com/user-attachments/assets/82365cbf-8f2e-4dee-a127-322c934b5315" />
