Source: https://www.w3schools.com/python/python_dsa_linkedlists.asp
<img width="2044" height="1058" alt="image" src="https://github.com/user-attachments/assets/345b1739-b4e8-4a86-a704-743fb8705a9f" />
<img width="1982" height="744" alt="image" src="https://github.com/user-attachments/assets/c61b880b-ea9a-4176-b151-32768bb745da" />
<img width="1902" height="630" alt="image" src="https://github.com/user-attachments/assets/312700fc-96ab-4af6-b33c-ba5e245848e4" />
<img width="1978" height="590" alt="image" src="https://github.com/user-attachments/assets/3dff66f1-8c40-4e5d-86fe-c5d42e52919f" />
<img width="2054" height="802" alt="image" src="https://github.com/user-attachments/assets/22d56e5c-1b52-4a8a-a280-31bb91698dd0" />
<img width="2016" height="1028" alt="image" src="https://github.com/user-attachments/assets/8246c934-d42f-436e-9498-8674d834c8ab" />
<img width="1534" height="1158" alt="image" src="https://github.com/user-attachments/assets/25e0896c-e296-41a6-9f83-efb76a7137cd" />

# Traversal of a Linked List
<img width="1952" height="962" alt="image" src="https://github.com/user-attachments/assets/3db84728-beba-4237-a1f0-d920dc048085" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

def traverseAndPrint(head):
  currentNode = head
  while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
  print("null")

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

traverseAndPrint(node1)
```

<img width="1916" height="926" alt="image" src="https://github.com/user-attachments/assets/3a3d5d8f-42cf-4ecc-84aa-f0570fd1deec" />

# Explanation of the Above Code

<img width="1708" height="926" alt="image" src="https://github.com/user-attachments/assets/766a80fa-dd09-4127-9aa1-877334bdae02" />
<img width="1138" height="964" alt="image" src="https://github.com/user-attachments/assets/5b322b05-a38b-41ec-89d7-f52759af796b" />
<img width="918" height="712" alt="image" src="https://github.com/user-attachments/assets/ba31d589-b1bf-4821-af80-062821f9cfe0" />
<img width="1488" height="982" alt="image" src="https://github.com/user-attachments/assets/6e65fd8c-6954-43ec-b14f-561f00e1b6c7" />
<img width="928" height="422" alt="image" src="https://github.com/user-attachments/assets/6e648f11-cd71-4d53-b3bf-f30c48f8c58d" />
<img width="1138" height="1132" alt="image" src="https://github.com/user-attachments/assets/b41ee62a-f78b-476e-bda1-56c8fc25cd0d" />
<img width="1248" height="948" alt="image" src="https://github.com/user-attachments/assets/3d306ccb-8e16-4b79-8103-94d0dc1792b5" />
<img width="874" height="708" alt="image" src="https://github.com/user-attachments/assets/10fb356f-f738-47c7-9654-e925b686c9f0" />
<img width="1126" height="948" alt="image" src="https://github.com/user-attachments/assets/d4e52542-b992-4de2-9034-866872524f3e" />
<img width="1278" height="1020" alt="image" src="https://github.com/user-attachments/assets/986791b7-4f80-4a92-8660-06e9f3b15f34" />
<img width="934" height="546" alt="image" src="https://github.com/user-attachments/assets/09f0f00b-8901-4fd7-9d1f-b16724fcddb7" />
<img width="1090" height="830" alt="image" src="https://github.com/user-attachments/assets/3133f0fe-478c-428f-b343-7c38fe40392e" />

# Fire Door Replacement Appointment
<img width="2196" height="762" alt="image" src="https://github.com/user-attachments/assets/f9f702a3-595d-41bf-829a-b1c039f82b37" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

def findLowestValue(head):
  minValue = head.data
  currentNode = head.next
  while currentNode:
    if currentNode.data < minValue:
      minValue = currentNode.data
    currentNode = currentNode.next
  return minValue

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

print("The lowest value in the linked list is:", findLowestValue(node1))

```


<img width="1872" height="894" alt="image" src="https://github.com/user-attachments/assets/ede2a009-e323-4ae2-a299-8c5e636d04d2" />

# Delete a Node in a Linked List
<img width="2028" height="1018" alt="image" src="https://github.com/user-attachments/assets/9342358b-7510-491b-a7a5-9ab3152bf978" />

# Explaining: Delete a Node in the Linked list
<img width="1782" height="966" alt="image" src="https://github.com/user-attachments/assets/97bf92a5-d2ed-48a6-af7d-9d2047823b50" />
<img width="1336" height="770" alt="image" src="https://github.com/user-attachments/assets/a27a1345-eb4a-4ef9-95e5-c8b38f37d119" />
<img width="1514" height="420" alt="image" src="https://github.com/user-attachments/assets/ff4967e2-79e9-4d36-bac5-e954adf5204b" />
<img width="1272" height="928" alt="image" src="https://github.com/user-attachments/assets/8f3a0457-b081-4490-83f8-16f1e4426982" />
<img width="1468" height="580" alt="image" src="https://github.com/user-attachments/assets/fa64e526-7de3-4313-8b0b-7d9914880e1f" />
<img width="1700" height="872" alt="image" src="https://github.com/user-attachments/assets/06326c0f-58a6-4bed-aff5-bfeb328c319b" />
<img width="1742" height="644" alt="image" src="https://github.com/user-attachments/assets/f1fef1b0-09f6-40d4-8a31-c8222a12f614" />
<img width="1502" height="1020" alt="image" src="https://github.com/user-attachments/assets/e8bb00d7-3d31-4bd1-85cc-ba2464eca209" />
# End of Delete linked list Node Explanation
<img width="952" height="222" alt="image" src="https://github.com/user-attachments/assets/d828b592-84b4-49a7-a449-0920c1864167" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

def traverseAndPrint(head):
  currentNode = head
  while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
  print("null")

def deleteSpecificNode(head, nodeToDelete):
  if head == nodeToDelete:
    return head.next

  currentNode = head
  while currentNode.next and currentNode.next != nodeToDelete:
    currentNode = currentNode.next

  if currentNode.next is None:
    return head

  currentNode.next = currentNode.next.next

  return head

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

print("Before deletion:")
traverseAndPrint(node1)

# Delete node4
node1 = deleteSpecificNode(node1, node4)

print("\nAfter deletion:")
traverseAndPrint(node1)
```
<img width="856" height="444" alt="image" src="https://github.com/user-attachments/assets/c09e1327-3949-46c9-9434-fc193268b127" />

<img width="1890" height="144" alt="image" src="https://github.com/user-attachments/assets/c43e201d-3390-4c55-a680-03eae93e506e" />

# Start of the explanation of the above code: CP
<img width="1664" height="986" alt="image" src="https://github.com/user-attachments/assets/67c7ca60-d732-4b17-a531-8c127a14239d" />
<img width="1162" height="332" alt="image" src="https://github.com/user-attachments/assets/7fd784e1-a1eb-4901-981f-6c68075a5050" />
<img width="1266" height="1256" alt="image" src="https://github.com/user-attachments/assets/d2993fb0-1128-4aec-8dfe-52cdcb5b1789" />
<img width="1640" height="1130" alt="image" src="https://github.com/user-attachments/assets/37c7eb6d-b840-4186-91eb-713da5a62475" />
<img width="1382" height="954" alt="image" src="https://github.com/user-attachments/assets/136f9ce2-67dd-42a7-89ef-fb29255c2a58" />
<img width="1844" height="1228" alt="image" src="https://github.com/user-attachments/assets/36d1876a-fd9f-4bda-ac4e-3caa96abd42a" />
<img width="1226" height="748" alt="image" src="https://github.com/user-attachments/assets/244e3e81-9603-470a-88e8-7553a83c3d71" />
<img width="1416" height="1022" alt="image" src="https://github.com/user-attachments/assets/dfb2b503-17c1-4972-8c0c-2666c79f6932" />
<img width="1322" height="1078" alt="image" src="https://github.com/user-attachments/assets/601aa0b1-10c6-4b45-9286-160b5fe4350b" />
<img width="1278" height="772" alt="image" src="https://github.com/user-attachments/assets/4ec03d89-e383-47b0-bb02-e306446e9765" />
<img width="1298" height="996" alt="image" src="https://github.com/user-attachments/assets/a448d36d-26c8-4d44-8901-e7752a39084b" />
# End of the above code: Teacher: CP
#Explaining Deleting Linked List Node: Teacher: G
<img width="1820" height="800" alt="image" src="https://github.com/user-attachments/assets/4ce685ec-ade7-4fb5-810a-fbcbf01c7c67" />
<img width="1668" height="794" alt="image" src="https://github.com/user-attachments/assets/9c445fa7-8721-42ee-9102-de2f10b93a5c" />
<img width="1658" height="512" alt="image" src="https://github.com/user-attachments/assets/523bdde5-dd14-481e-b93b-d9d6bcbcbff2" />

<img width="1576" height="694" alt="image" src="https://github.com/user-attachments/assets/60c26651-8f5a-4c14-97df-9c72af7e6351" />
<img width="1718" height="530" alt="image" src="https://github.com/user-attachments/assets/0203d390-b23d-499a-b699-88d443c83453" />

<img width="1634" height="724" alt="image" src="https://github.com/user-attachments/assets/edec1767-fd33-4e55-9fa2-b5760c6e3087" />
<img width="1878" height="826" alt="image" src="https://github.com/user-attachments/assets/7f1b21bd-da83-4e10-b5c7-8f2359d99fad" />
<img width="1854" height="750" alt="image" src="https://github.com/user-attachments/assets/8bfb51d5-a40b-4922-9f78-654df94b42b3" />
<img width="1770" height="934" alt="image" src="https://github.com/user-attachments/assets/69bf2427-5ef2-48ee-942e-aa116c8e1fa8" />

<img width="1998" height="980" alt="image" src="https://github.com/user-attachments/assets/3fa233db-b32a-44db-baf0-93c6eaef7181" />

<img width="1600" height="872" alt="image" src="https://github.com/user-attachments/assets/acd27aa3-3de6-43f6-9af3-dfbb1b7de8ce" />

# End of the above code explanation