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

# Insert a Node in a Linked List
<img width="1990" height="1028" alt="image" src="https://github.com/user-attachments/assets/8ca3875c-30a8-4d04-8632-975c7062b7a5" />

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

def insertNodeAtPosition(head, newNode, position):
  if position == 1:
    newNode.next = head
    return newNode

  currentNode = head
  for _ in range(position - 2):
    if currentNode.next is None:
      break
    currentNode = currentNode.next

  newNode.next = currentNode.next
  currentNode.next = newNode
  return head

node1 = Node(7)
node2 = Node(3)
node3 = Node(2)
node4 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4

print("Original list:")
traverseAndPrint(node1)

# Insert a new node with value 97 at position 2
newNode = Node(97)
node1 = insertNodeAtPosition(node1, newNode, 2)

print("\nAfter insertion:")
traverseAndPrint(node1)

```
<img width="676" height="274" alt="image" src="https://github.com/user-attachments/assets/353c8ffd-bec9-4fb0-a764-6bfc76e0fab7" />
<img width="1854" height="126" alt="image" src="https://github.com/user-attachments/assets/bafa38c9-2e29-4307-93e5-4beff6d039c9" />
# Explanation: for _in range()-part: start
<img width="1698" height="556" alt="image" src="https://github.com/user-attachments/assets/fda5c835-cdae-4a1e-9497-6027651a84dc" />
<img width="1656" height="666" alt="image" src="https://github.com/user-attachments/assets/a78c8420-7ef4-49d9-abe9-99e837ac80bd" />
<img width="1580" height="968" alt="image" src="https://github.com/user-attachments/assets/29133dbb-8b02-4aa9-b0b1-b27fbb46defa" />
<img width="1814" height="788" alt="image" src="https://github.com/user-attachments/assets/ebd42fef-13a1-44cc-9200-23b6fc9e9ec4" />
<img width="1654" height="1076" alt="image" src="https://github.com/user-attachments/assets/1bfdfde2-0ba8-42e8-bae1-df93fd788c78" />
<img width="1594" height="972" alt="image" src="https://github.com/user-attachments/assets/123b892b-af60-4a8d-817c-693f3a5a45eb" />
<img width="1612" height="890" alt="image" src="https://github.com/user-attachments/assets/23db14e5-a6d8-4930-9f3e-e38ea0aa5f0b" />
<img width="1632" height="922" alt="image" src="https://github.com/user-attachments/assets/5421b31b-2871-4a4c-b9b2-93a2c0d4154e" />
<img width="1660" height="746" alt="image" src="https://github.com/user-attachments/assets/726f8ebf-ae66-41d4-b212-c128f32c4c22" />
<img width="1562" height="1126" alt="image" src="https://github.com/user-attachments/assets/6a35531f-f768-46cc-b655-bc2bb9b9e8c2" />
<img width="1636" height="926" alt="image" src="https://github.com/user-attachments/assets/5bfd6479-4ac3-48ef-af31-6e7cd92ef935" />
<img width="1654" height="730" alt="image" src="https://github.com/user-attachments/assets/dfc53181-511b-4c4d-90f6-577fdd531e65" />
<img width="1218" height="824" alt="image" src="https://github.com/user-attachments/assets/cb48e21e-572e-4d0a-8327-64d73e74553d" />
<img width="1582" height="1138" alt="image" src="https://github.com/user-attachments/assets/d156970a-9ebc-47df-8c7e-3c0721c1918a" />

# Explanation: for _in range()-part: End
# Explanation of the above code: Teacher: CP

<img width="1622" height="674" alt="image" src="https://github.com/user-attachments/assets/a2652214-51a0-422f-97a4-5564683729bc" />
<img width="1276" height="622" alt="image" src="https://github.com/user-attachments/assets/dd320600-29ea-4dcb-bf40-fa2f2e792f03" />
<img width="1236" height="856" alt="image" src="https://github.com/user-attachments/assets/edfe8239-32d9-4603-9534-0b19bb099112" />
<img width="1250" height="842" alt="image" src="https://github.com/user-attachments/assets/f731c715-790f-426d-9d0a-bce388ae3ea0" />
<img width="1458" height="818" alt="image" src="https://github.com/user-attachments/assets/c5c038ce-9bc0-4a49-9c04-19c43ac51701" />
<img width="1650" height="868" alt="image" src="https://github.com/user-attachments/assets/ab4f49b7-9323-4bde-b66b-2f52546a3743" />
<img width="1318" height="766" alt="image" src="https://github.com/user-attachments/assets/cf6843f1-d7ee-468d-9a6f-225ea9bfd8a1" />
<img width="1344" height="1050" alt="image" src="https://github.com/user-attachments/assets/b3da4282-d8cd-445a-8df2-b95a6441309f" />
<img width="1276" height="1054" alt="image" src="https://github.com/user-attachments/assets/bac21ef3-deba-48e5-b4b8-560fbd211f46" />
<img width="1156" height="820" alt="image" src="https://github.com/user-attachments/assets/327b54a1-a8cb-4430-ad31-50acd69d7e73" />
<img width="1284" height="1032" alt="image" src="https://github.com/user-attachments/assets/9edac398-6cf6-41ff-ab48-7eb8bb79b3d2" />
<img width="1328" height="658" alt="image" src="https://github.com/user-attachments/assets/36656e90-59f1-4500-9212-5eed5d2a8eb0" />
<img width="1002" height="720" alt="image" src="https://github.com/user-attachments/assets/775649b6-7e03-496b-95d8-906bec111ba5" />
<img width="890" height="394" alt="image" src="https://github.com/user-attachments/assets/1a968bb6-0163-4ea6-8cb4-d108070fa761" />

# Explanation of the Code: G
<img width="1680" height="908" alt="image" src="https://github.com/user-attachments/assets/dce4dc44-5993-4a88-8fd3-13c7efdaa3c6" />
<img width="1650" height="678" alt="image" src="https://github.com/user-attachments/assets/3ee8340f-01ce-4e32-a6d9-6124df4cc356" />
<img width="1630" height="818" alt="image" src="https://github.com/user-attachments/assets/eaad79ec-5a17-45f9-902d-0ab5ba758ee2" />
<img width="1698" height="904" alt="image" src="https://github.com/user-attachments/assets/a8047943-e587-4835-b638-212ea70e3ec9" />
<img width="1706" height="1098" alt="image" src="https://github.com/user-attachments/assets/ca7e78e2-fede-41b7-8ab1-43315e94791b" />
<img width="1748" height="1088" alt="image" src="https://github.com/user-attachments/assets/cd2e3f05-eec2-40ad-9b2e-3bee6af39279" />
<img width="1632" height="522" alt="image" src="https://github.com/user-attachments/assets/a78ef2a3-c122-422d-86cf-210e955d6d77" />
# Teacher: CH
<img width="1690" height="1042" alt="image" src="https://github.com/user-attachments/assets/bd3d8802-bb85-46a9-bdc1-b27608907bf8" />
<img width="1390" height="1212" alt="image" src="https://github.com/user-attachments/assets/d7f43b16-6bb9-434e-9de2-0b3b6d2c63bb" />
<img width="1424" height="1030" alt="image" src="https://github.com/user-attachments/assets/ba23fd11-a734-40f5-bca0-8f4a5b93b0fa" />

<img width="1250" height="1120" alt="image" src="https://github.com/user-attachments/assets/8f4d553b-577e-405e-b314-ec77bed797d5" />
<img width="1312" height="760" alt="image" src="https://github.com/user-attachments/assets/035fb428-3674-4e8a-ad8b-160081902b6a" />
<img width="1210" height="1118" alt="image" src="https://github.com/user-attachments/assets/dc666b3b-4b0e-48d7-8290-9775142776c4" />
<img width="1396" height="1134" alt="image" src="https://github.com/user-attachments/assets/b342d229-f361-4309-8bcf-9b4be9cac850" />
<img width="1330" height="880" alt="image" src="https://github.com/user-attachments/assets/adc74c91-b6cc-4f32-8b72-2a6833f2b24e" />
<img width="1354" height="600" alt="image" src="https://github.com/user-attachments/assets/935fa037-9e29-4eef-81ba-e8e418cfaf9b" />
<img width="1830" height="1158" alt="image" src="https://github.com/user-attachments/assets/2816ef44-33b9-4d28-8a20-42aa6e076b45" />
<img width="1468" height="690" alt="image" src="https://github.com/user-attachments/assets/37f530fe-befa-4ea7-bd1c-2843ed2097ef" />
<img width="1512" height="1044" alt="image" src="https://github.com/user-attachments/assets/85d18f52-8282-40bb-904b-ac9aeb181f75" />
<img width="1264" height="1018" alt="image" src="https://github.com/user-attachments/assets/3b8eb568-b639-4aa1-ba41-495622e8d585" />
<img width="1398" height="1188" alt="image" src="https://github.com/user-attachments/assets/e8e89c88-48f2-491f-b734-9330c2de949d" />
<img width="1488" height="848" alt="image" src="https://github.com/user-attachments/assets/02bbc614-2d9c-4ca0-8a9a-8373e37c4677" />
<img width="1252" height="670" alt="image" src="https://github.com/user-attachments/assets/3e0875a6-9b48-478c-a7f3-668605f88c50" />
<img width="1448" height="1080" alt="image" src="https://github.com/user-attachments/assets/75f6f857-01a6-4fe3-a26c-a0e3cb9c7f5f" />
<img width="1426" height="1076" alt="image" src="https://github.com/user-attachments/assets/0c215de1-2f30-4d81-9e79-88ce8dfc988c" />
<img width="1060" height="1024" alt="image" src="https://github.com/user-attachments/assets/034b7eb1-aea0-4981-81cd-0f1d78e334fa" />
<img width="1204" height="1082" alt="image" src="https://github.com/user-attachments/assets/21f7ff87-19df-4a43-8355-9928bcac67a2" />
<img width="1488" height="1166" alt="image" src="https://github.com/user-attachments/assets/575affdc-d45e-44fc-ab79-a9289be744d4" />
<img width="1472" height="438" alt="image" src="https://github.com/user-attachments/assets/563eb4c7-c3b9-4584-a3a1-b927e73f2d86" />
<img width="1342" height="858" alt="image" src="https://github.com/user-attachments/assets/c2acad01-5fa6-4e87-b87b-fc2782d40057" />
<img width="984" height="692" alt="image" src="https://github.com/user-attachments/assets/5f2169e8-bf6e-4e4f-a9be-8be68ad970b1" />
<img width="1042" height="1054" alt="image" src="https://github.com/user-attachments/assets/03f52a37-4a2a-4679-b435-e5b17916cb49" />
```python

do NOT store raw data.

They store:
# references/pointers to node objects

---

# 25. Node Structure

Each node contains:

| Part | Meaning |
|---|---|
| `data` | actual value |
| `next` | reference to next node |

---

# 26. Visual Summary

Conceptually:

```python id="
```
<img width="682" height="400" alt="image" src="https://github.com/user-attachments/assets/4678b4c0-d0af-4d10-95ee-b4475d0a3d61" />

```python

---

# 27. Important Python Clarification

Python hides actual memory addresses.

Unlike C/C++:
- you rarely directly see addresses
- but references still exist internally

So linked lists in Python still fundamentally work through references.

---

# 28. Golden Rule

## `head`

= reference to node object

---

## `head.data`

= actual value inside node

---

## `head.next`

= reference to next node

This distinction is absolutely central to understanding linked lists and DSA.
```

# End of node insertion code

# Explanation of last two lines: start
<img width="1694" height="932" alt="image" src="https://github.com/user-attachments/assets/1b0efb6a-5e57-4b83-9900-ba3d7538f7e8" />
<img width="1560" height="1100" alt="image" src="https://github.com/user-attachments/assets/ce3feb1d-73e9-4a3d-91ce-c9b79da06f41" />
<img width="1514" height="1020" alt="image" src="https://github.com/user-attachments/assets/589c912b-1497-4fa9-9db1-383c8b67cf69" />
<img width="1586" height="964" alt="image" src="https://github.com/user-attachments/assets/15424dc5-d8a8-4c90-9691-a6eb9b5d60d3" />
<img width="1394" height="1096" alt="image" src="https://github.com/user-attachments/assets/6c25c5f5-477d-408e-8905-9c7f3524192e" />
<img width="1592" height="686" alt="image" src="https://github.com/user-attachments/assets/22f1964a-38e2-47ce-ad71-b19ee0969056" />
<img width="1532" height="1030" alt="image" src="https://github.com/user-attachments/assets/dadc3a70-df1c-4d9f-a543-1d7a92f6d26e" />
<img width="1662" height="778" alt="image" src="https://github.com/user-attachments/assets/913468a7-8aaf-4530-bd80-3f0c09440d01" />
<img width="1520" height="968" alt="image" src="https://github.com/user-attachments/assets/20a324e7-d5ec-4b1e-9732-4a4b19fe6efa" />
<img width="1680" height="1080" alt="image" src="https://github.com/user-attachments/assets/97ca32e4-71a8-4958-8d9b-bc5acc9a8b2c" />

# Explanation of last two lines: End
# Explanation of not returning whole linked list: start
<img width="1794" height="598" alt="image" src="https://github.com/user-attachments/assets/f7e7442f-cc55-433a-abdc-7ce33d6a33f2" />
<img width="1814" height="1092" alt="image" src="https://github.com/user-attachments/assets/69ef63cb-c709-497c-a0d1-2b05fd2223f9" />
<img width="1836" height="1078" alt="image" src="https://github.com/user-attachments/assets/14b8e175-e1d5-4f80-ba2c-585dd088f0b0" />
<img width="1720" height="434" alt="image" src="https://github.com/user-attachments/assets/f468dbf4-549c-436b-96ae-3a9aff67c979" />
<img width="1674" height="1202" alt="image" src="https://github.com/user-attachments/assets/eb24ca07-063c-408f-8ab7-488455b53419" />
<img width="1430" height="486" alt="image" src="https://github.com/user-attachments/assets/0641eb58-9317-4b9c-8e19-d439ca91fd1a" />
<img width="1760" height="762" alt="image" src="https://github.com/user-attachments/assets/a1510075-abd3-44d7-8253-35df446e6469" />
<img width="1674" height="774" alt="image" src="https://github.com/user-attachments/assets/f445042e-b63d-4f96-ab88-ee2233e8bb31" />
<img width="1644" height="1174" alt="image" src="https://github.com/user-attachments/assets/5d10e327-5bc9-4d9a-a45b-8396c77f6db7" />

# Explanation of not returning whole linked list: end
# Time Complexity of Linked Lists Operations

<img width="1924" height="816" alt="image" src="https://github.com/user-attachments/assets/de12c952-5ee3-49b6-9584-9ac85830e3c1" />

<img width="1636" height="676" alt="image" src="https://github.com/user-attachments/assets/7ed27fc7-2489-4cc6-88f8-bb98ce858768" />
<img width="1572" height="842" alt="image" src="https://github.com/user-attachments/assets/ab876099-47c0-4426-bfa4-36bae802532f" />
<img width="1654" height="814" alt="image" src="https://github.com/user-attachments/assets/625be6a3-faec-40f6-8be6-4421cc6a8f4b" />
<img width="1728" height="1174" alt="image" src="https://github.com/user-attachments/assets/fca2c33f-73c9-4cce-850e-098bd9c54ff6" />
<img width="1724" height="902" alt="image" src="https://github.com/user-attachments/assets/bd50b056-c071-4242-803f-6117cc99c7bd" />
<img width="1790" height="1062" alt="image" src="https://github.com/user-attachments/assets/344f4930-173c-4ca6-b25f-7a6abfc5dcfd" />
<img width="1242" height="686" alt="image" src="https://github.com/user-attachments/assets/619c4f23-bdf8-4365-99cd-07f01657a7f3" />
<img width="1240" height="676" alt="image" src="https://github.com/user-attachments/assets/1b9da4d1-36d4-4084-9478-900f0025d5c1" />
<img width="1266" height="844" alt="image" src="https://github.com/user-attachments/assets/5a153111-4f82-4cab-87f5-f2d9b604b8bf" />
<img width="1396" height="820" alt="image" src="https://github.com/user-attachments/assets/f7196a71-35ca-46ca-919c-ec238bff1575" />
<img width="1696" height="654" alt="image" src="https://github.com/user-attachments/assets/23fb467c-e62f-4bb4-8d70-205a88f791c5" />
<img width="1696" height="448" alt="image" src="https://github.com/user-attachments/assets/5292ca92-266b-4caa-85f2-a021420f7e68" />
