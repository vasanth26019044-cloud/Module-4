## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

Add code here

dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'c': 4, 'd': 5, 'e': 6}

def merge(d1, d2):
    return {**d1, **d2}

result = merge(dict1, dict2)
print(result)

## Output

<img width="1567" height="403" alt="image" src="https://github.com/user-attachments/assets/86c787b4-486a-4c62-84f4-129b1fdc0d7c" />


## Result

Thus, the Python program to merge two dictionaries using the ** unpacking operator was written and executed successfully, and the output was verified.
