## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge(dict1, dict2):
    result = {**dict1, **dict2}
    return result

dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'d': 40, 'e': 50, 'f': 60}

merged_dict = merge(dict1, dict2)

print("Merged Dictionary:", merged_dict)
```

## Output
<img width="777" height="50" alt="image" src="https://github.com/user-attachments/assets/a398add6-5b69-4ed7-bd7f-5ed186e2a472" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was successfully executed.
