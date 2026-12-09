# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```

# Step 1: Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Set visualization style
sns.set(style="whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)

# Step 2: Load Titanic dataset
df = sns.load_dataset("titanic")

print("Dataset Loaded Successfully!\n")
print(df.head())

# Step 3: Visualize missing values using a heatmap
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()

# Step 4: Countplot - Number of passengers by gender
plt.figure(figsize=(8, 5))
sns.countplot(x='sex', data=df, palette='Set2')
plt.title("Count of Passengers by Gender")
plt.xlabel("Sex")
plt.ylabel("Count")
plt.show()

# Step 5: Countplot - Survival status by passenger class
plt.figure(figsize=(8, 5))
sns.countplot(x='survived', hue='pclass', data=df, palette='Set1')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title='Pclass')
plt.show()

# Step 6: Histogram - Distribution of passenger ages
plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 7: Boxplot - Age vs Passenger Class
plt.figure(figsize=(8, 5))
sns.boxplot(x='pclass', y='age', data=df, palette='pastel')
plt.title("Age Distribution Across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 8: Pairplot - Relationships among numerical features
sns.pairplot(
   df[['age', 'fare', 'pclass', 'survived']],
   hue='survived',
   palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 9: Correlation heatmap
corr = df.select_dtypes(include='number').corr()

plt.figure(figsize=(10, 7))
sns.heatmap(corr, annot=True, cmap='Blues', linewidths=0.5)
plt.title("Correlation Matrix Heatmap")
plt.show()
```
<img width="794" height="607" alt="ex ds 06 - 1" src="https://github.com/user-attachments/assets/d7247ab0-bb8d-44eb-9362-f6d220bc04d2" />

<img width="699" height="473" alt="ex ds 06 - 2" src="https://github.com/user-attachments/assets/cf90ae4a-89b2-4f97-babc-a2021cfdafe4" />

<img width="699" height="473" alt="ex ds 06 - 3" src="https://github.com/user-attachments/assets/31e0ffd2-e90e-4f27-a5f5-1f18058fe1c9" />

<img width="690" height="473" alt="ex ds 06 - 4" src="https://github.com/user-attachments/assets/d61b5b33-7f9a-45e0-861c-7717db96b97e" />

<img width="690" height="473" alt="ex ds 06 - 5" src="https://github.com/user-attachments/assets/d5721c8f-0cec-4842-8854-ac52d155be78" />

# Result:
To successfully verify the Data Visualization using seaborn python library for the given datas.


