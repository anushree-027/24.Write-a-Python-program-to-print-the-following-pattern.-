# 24.Write-a-Python-program-to-print-the-following-pattern.-
1)    for i in range(1, 6):
    for j in range(i):
        print("*", end=" ")
    print()
 out put:
*
* *
* * *
* * * *
* * * * *
(b) Right-aligned star pattern
        *
      * *
    * * *
  * * * *
* * * * *

Python Program
n = 5

for i in range(1, n + 1):
    print("  " * (n - i), end="")
    for j in range(i):
        print("*", end=" ")
    print()
  (c) Alphabet pattern
A
A B
A B C
A B C D
A B C D E

Python Program
for i in range(1, 6):
    ch = ord('A')
    for j in range(i):
        print(chr(ch), end=" ")
        ch = ch + 1
    print()
  
