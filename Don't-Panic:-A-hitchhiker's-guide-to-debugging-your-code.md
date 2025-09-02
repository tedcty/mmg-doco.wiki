> **I'd far rather be happy than right any day.**

# Overview
As old software engineering saying goes "You will spend 90% time debugging and 10% on actually coding!", know how to do this effectively is a skill you will need to know how to do to stop yourself from going mad or stop yourself thinking  "Would it save you a lot of time if I just gave up and went mad now?". The following is the list of common bug you will find yourself trying to squish and the way to hopefully find and fix it.

# File list Error
## The problem
The file list is not in order when reading the file list using os.listdir function in python.
i.e. ['walk_1.trc', 'walk_10.trc', 'walk_11.trc', 'walk_2.trc', .....]
## The solution
There are a few ways the fix this problem.
1. Rename the files i.e. put leading zeros in the filename, for example, ['walk_001.trc', 'walk_002.trc', ... , 'walk_010.trc', 'walk_011.trc']
2. If you need an output filename that keep the same order as the input filename. Use the input filename to generate the new filename:
    ```python
    input_filename = "Walk_2.trc"
    output_filename = input_filename[:input_filename.rindex('.')]
    ```
    This exploit the convention that the last '.' is usually denote what comes next is the file extension.
3. If you know the filename pattern, you can generate a custom order list to read your files.
    ```python
    input_filenames = ["walk_{0}.trc".format(i) for i in range(0, 11)]
    ```

# Reference/ pointer Error
## The problem
Copying a variable for editing but it also changes the orginal variable. This is a debug that can be a bit hard to pin down. But the general issues the copy only copied the memory reference pointer and not the object or value held by the variable.

## The solution
When copying the variable use the copy's deepcopy function.

```python
import copy

old_variable = np.array([1,2,3,4,5])
new_variable = copy.deepcopy(old_variable)
```