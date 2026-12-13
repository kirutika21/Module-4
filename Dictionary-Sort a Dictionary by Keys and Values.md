# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
d = {'banana': 3, 'apple': 1, 'orange': 2, 'grapes': 4}

print("Original Dictionary:", d)

# Sort dictionary by keys
sort_keys = dict(sorted(d.items()))
print("Dictionary sorted by keys:", sort_keys)

# Sort dictionary by values
sort_values = dict(sorted(d.items(), key=lambda item: item[1]))
print("Dictionary sorted by values:", sort_values)
```

## Sample Output
<img width="823" height="75" alt="image" src="https://github.com/user-attachments/assets/de577b3f-7d05-4205-ad75-d14afd6218d5" />

## Result
Thus, the Python program to sort a dictionary in alphabetical order by keys and in ascending order by values was successfully executed.

