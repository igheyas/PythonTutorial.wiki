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

# Pre-order Traversal of Binary Trees
<img width="1996" height="564" alt="image" src="https://github.com/user-attachments/assets/b088d1bd-0a42-4672-8ce6-1efaa3a84ac6" />

# Explanation: start: Pre-order Traversal of Binary trees
<img width="1638" height="892" alt="image" src="https://github.com/user-attachments/assets/d78f287d-a3ec-4340-a5b0-2ec90d8562b0" />
<img width="1174" height="976" alt="image" src="https://github.com/user-attachments/assets/c6535f99-a3cf-4930-b675-d0b97aeae288" />
<img width="1384" height="534" alt="image" src="https://github.com/user-attachments/assets/04bc81da-7fa3-464c-8eed-f0282f792929" />
<img width="1758" height="1022" alt="image" src="https://github.com/user-attachments/assets/66b9d235-7da6-4976-a71d-bec388ec95ee" />
<img width="1778" height="1086" alt="image" src="https://github.com/user-attachments/assets/95baeac4-a8c1-4686-bc97-93c18ea3c588" />
<img width="1382" height="762" alt="image" src="https://github.com/user-attachments/assets/64d5dfba-5778-40ec-97a5-cc7fcab0c2e5" />
<img width="1244" height="762" alt="image" src="https://github.com/user-attachments/assets/a60e7976-7223-4da5-b760-12f22e787e86" />
<img width="1180" height="642" alt="image" src="https://github.com/user-attachments/assets/46676225-ebfc-4bbe-84df-18c6398453a5" />

# Explanation: End: Pre-order Traversal of Binary Trees