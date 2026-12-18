## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'c': 30, 'd': 4, 'e': 5}

def merge():
    merged = {**dict1, **dict2}
    return merged

result = merge()
print("Merged dictionary:", result)

## Output

Merged dictionary: {'a': 1, 'b': 2, 'c': 30, 'd': 4, 'e': 5}

## Result
The Python program successfully defines the merge() function using dictionary unpacking ({**dict1, **dict2}) to combine dict1 and dict2, with dict2's value (30) overwriting dict1's value (3) for the overlapping key 'c'.
