# CarDekho-Data-Analysis
Cleaned and analyzed a CarDekho car sales dataset to identify market trends and customer preferences. Performed data cleaning, aggregation, and visualization using Excel charts and pivot tables to highlight top-selling brands and price segments. Tools: MS Excel Key Skills: Data Cleaning • Visualization • Business Insights


import pandas as pd
import numpy as np
from sklearn.preprocessing import StandardScaler
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("cardekho.csv")

df['mileage(km/ltr/kg)'] = df['mileage(km/ltr/kg)'].fillna(df['mileage(km/ltr/kg)'].median())
df['engine'] = df['engine'].fillna(df['engine'].median())
df['seats'] = df['seats'].fillna(df['seats'].median())
df['max_power'] = df['max_power'].replace('null', np.nan)
df['max_power'] = df['max_power'].astype(str).str.extract('(\d+\.?\d*)')[0].astype(float)
df['max_power'] = df['max_power'].fillna(df['max_power'].median())

df = pd.get_dummies(df, columns=['fuel', 'seller_type', 'transmission', 'owner'], drop_first=True)

numeric_cols = ['year', 'selling_price', 'km_driven', 'mileage(km/ltr/kg)', 'engine', 'max_power', 'seats']
Q1 = df[numeric_cols].quantile(0.25)
Q3 = df[numeric_cols].quantile(0.75)
IQR = Q3 - Q1
df = df[~((df[numeric_cols] < (Q1 - 1.5 * IQR)) | (df[numeric_cols] > (Q3 + 1.5 * IQR))).any(axis=1)]

scaler = StandardScaler()
df[numeric_cols] = scaler.fit_transform(df[numeric_cols])

plt.figure(figsize=(10,6))
sns.heatmap(df[numeric_cols].corr(), annot=True, cmap='coolwarm', fmt=".2f")
plt.title("Correlation Heatmap of Numeric Features")
plt.show()

df_original = pd.read_csv("cardekho.csv")

plt.figure(figsize=(8,5))
sns.barplot(data=df_original, x='fuel', y='selling_price', estimator=np.mean, errorbar=None, palette='Set2')
plt.title("Average Selling Price by Fuel Type")
plt.xlabel("Fuel Type")
plt.ylabel("Average Selling Price (₹)")
plt.show()

plt.figure(figsize=(8,5))
sns.barplot(data=df_original, x='fuel', y='mileage(km/ltr/kg)', estimator=np.mean, errorbar=None, palette='Set3')
plt.title("Average Mileage by Fuel Type")
plt.xlabel("Fuel Type")
plt.ylabel("Mileage (km/l)")
plt.show()

plt.figure(figsize=(7,5))
sns.boxplot(data=df_original, x='transmission', y='selling_price', palette='Pastel1')
plt.title("Selling Price Distribution by Transmission Type")
plt.xlabel("Transmission")
plt.ylabel("Selling Price (₹)")
plt.show()

plt.figure(figsize=(10,5))
sns.barplot(data=df_original, x='owner', y='selling_price', estimator=np.mean, errorbar=None, palette='Accent')
plt.title("Average Selling Price by Owner Type")
plt.xlabel("Owner Type")
plt.ylabel("Average Selling Price (₹)")
plt.show()
