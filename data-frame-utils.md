
# TOC

- [to_markdown color](#to_markdown-color)
  [to_html](#to_html-styled)
- write dataframe to sheet openpyxl
- https://stackoverflow.com/questions/20461165/how-to-convert-index-of-a-pandas-dataframe-into-a-column
- https://stackoverflow.com/questions/53218931/how-to-unnest-explode-a-column-in-a-pandas-dataframe-into-multiple-rows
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

- https://stackoverflow.com/questions/70357118/openpyxl-dataframe-to-rows-onto-existing-sheet
- ------- data frame explode ------
- https://stackoverflow.com/questions/66001724/how-to-explode-pandas-dataframe-based-on-number-value-in-a-specific-column


### pandas dtype

- To o create an empty Pandas DataFrame with specified column names and data types, you can use the following approach:
```
import pandas as pd

# Define the schema for your DataFrame
schema = {
    "Name": str,
    "Age": int,
    "City": str
}

# Create an empty DataFrame using the schema
df = pd.DataFrame(columns=schema.keys()).astype(schema)

print(df)
```

### pandas concat

```

```

### to_markdown color



```

import pandas as pd

df = pd.DataFrame({'A': [1, 2, -3], 'B': [4, -5, 6]})

# Apply styling to the DataFrame
def color_negative_red(val):
    color = 'red' if val < 0 else 'black'
    return 'color: %s' % color

styled_df = df.style.applymap(color_negative_red)

# Convert the styled DataFrame to markdown
markdown_table = styled_df.to_markdown()

print(markdown_table)
```

### to_html styled

- https://stackoverflow.com/questions/45664519/export-pandas-styled-table-to-image-file
- https://stackoverflow.com/questions/35634238/how-to-save-a-pandas-dataframe-table-as-a-png
