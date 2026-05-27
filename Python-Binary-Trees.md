Source: https://www.w3schools.com/python/python_dsa_binarytrees.asp
<img width="1314" height="602" alt="image" src="https://github.com/user-attachments/assets/50231866-6578-429a-9995-a382cb7d2266" />
<img width="1928" height="642" alt="image" src="https://github.com/user-attachments/assets/30abb21d-73d8-4276-aeac-5ba371f126e4" />
<img width="2000" height="960" alt="image" src="https://github.com/user-attachments/assets/9eb0d364-6336-4c40-ba51-11cccb0b5537" />
<img width="902" height="232" alt="image" src="https://github.com/user-attachments/assets/44e4fe9f-c546-4e1e-9a12-eeeec8f601df" />

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None

root = TreeNode('R')
nodeA = TreeNode('A')
nodeB = TreeNode('B')
nodeC = TreeNode('C')
nodeD = TreeNode('D')
nodeE = TreeNode('E')
nodeF = TreeNode('F')
nodeG = TreeNode('G')

root.left = nodeA
root.right = nodeB

nodeA.left = nodeC
nodeA.right = nodeD

nodeB.left = nodeE
nodeB.right = nodeF

nodeF.left = nodeGhttps://www.w3schools.com/

# Test
print("root.right.left.data:", root.right.left.data)

```
<img width="804" height="236" alt="image" src="https://github.com/user-attachments/assets/f4f7f602-bcbd-4e96-b50c-b570bbc51230" />

# Types of Binary Trees
<img width="1992" height="926" alt="image" src="https://github.com/user-attachments/assets/21fde546-1220-4e92-a4db-d59cbb69d7d6" />

# Explanation: Start of Binary Tree Types


<img width="1592" height="1050" alt="image" src="https://github.com/user-attachments/assets/9439a0fe-e081-4b95-add6-1b2990068bb2" />
<img width="1408" height="814" alt="image" src="https://github.com/user-attachments/assets/9673a5a8-5a7f-4301-955d-a5454b361508" />
<img width="1354" height="392" alt="image" src="https://github.com/user-attachments/assets/8dba3953-9184-4b58-9e67-7f77861fa348" />
<img width="1500" height="450" alt="image" src="https://github.com/user-attachments/assets/14468348-eeae-41bf-b186-1b0a52ebe08f" />
<img width="1416" height="654" alt="image" src="https://github.com/user-attachments/assets/f38742c4-05a9-47c5-824b-c042b3926219" />
<img width="1466" height="650" alt="image" src="https://github.com/user-attachments/assets/d14e9537-0086-4be3-9e6d-b5d06f730c9c" />

# Explanation: End of Binary Tree Types
<img width="1914" height="1060" alt="image" src="https://github.com/user-attachments/assets/fadb8db3-8311-42fd-b907-31bd96ae463c" />
