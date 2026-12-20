# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
Add code here

f = open("/tmp/story.txt", "w")
f.write("The sun was bright.\n")
f.write("A bird sang a song.\n")
f.write("There was a gentle breeze.\n")
f.write("Everyone felt happy.\n")
f.close()

count = 0

f = open("/tmp/story.txt", "r")

for line in f:
    if line[0] != 'T':
        count += 1

f.close()

print(count)

## Output

<img width="1302" height="602" alt="image" src="https://github.com/user-attachments/assets/8391ec40-86d3-4a5e-8ddd-04846118b182" />


## Result

Thus, the Python program to count the number of lines in the file story.txt that do not start with the alphabet 'T' was written and executed successfully, and the output was verified.
