

- write dataframe to sheet openpyxl
-
```
import pandas as pd
from openpyxl import load_workbook

# Sample DataFrame
df = pd.DataFrame({'Name': ['John', 'Mary'], 'Age': [25, 30]})

# Load the workbook (if it exists) or create a new one
try:
    wb = load_workbook('output.xlsx')
except FileNotFoundError:
    wb = Workbook()

# Get the active sheet or create a new one
if 'Sheet1' in wb.sheetnames:
    ws = wb['Sheet1']
else:
    ws = wb.active
    ws.title = 'Sheet1'

# Write the DataFrame to the sheet
for r in dataframe_to_rows(df, index=False, header=True):
    ws.append(r)

# Save the workbook
wb.save('output.xlsx')
```