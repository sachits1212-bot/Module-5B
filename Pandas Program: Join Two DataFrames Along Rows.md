# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = pd.DataFrame({
    'student_id': ['S1', 'S2', 'S3', 'S4', 'S5'],
    'name': ['Danniella Fenton', 'Ryder Storey', 'Bryce Jensen', 'Ed Bernal', 'Kwame Morin'],
    'marks': [200, 210, 190, 222, 199]
})

student_data2 = pd.DataFrame({
    'student_id': ['S6', 'S7', 'S8', 'S9', 'S10'],
    'name': ['Scarlett Bateman', 'Jeanice Griffiths', 'Kai Vong', 'Sidney', 'Varun'],
    'marks': [204, 211, 193, 220, 210]
})

new_data = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)
print(new_data)
```

## Output
```
  student_id               name  marks
0         S1   Danniella Fenton    200
1         S2       Ryder Storey    210
2         S3       Bryce Jensen    190
3         S4          Ed Bernal    222
4         S5        Kwame Morin    199
5         S6   Scarlett Bateman    204
6         S7  Jeanice Griffiths    211
7         S8           Kai Vong    193
8         S9             Sidney    220
9        S10              Varun    210
```

## Result
Hence, `pd.concat()` with `axis=0` joins the two DataFrames along rows and assigns the combined data to the new DataFrame `new_data`.
