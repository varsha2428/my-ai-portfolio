# 04: Spreadsheet Analysis

## Tool(s) used: ChatGPT and Google Sheets
## Dataset: clean_sales_dataset.csv
## AI helped with: Understanding formulas, calculating regional sales, identifying trends and preparing a sales summary.



## Part A: Cleaning
| Problem found | How the AI suggested fixing it | Did I apply it? (Y/N) |
|---------------|--------------------------------|-----------------------|
| No missing values |Check for blank cells  | Not required |
|  No duplicate rows| Check and remove duplicate records |Not required  |
|  No extra spaces|Check region names for consistent formatting  |Not required  |


## Part B: Formulas
### Prompt used
```
Act as a spreadsheet data analyst.

Suggest Google Sheets formulas to:
1. Calculate total sales per region.
2. Calculate average sales per region.
3. Calculate total sales for November 2026.

Explain each formula in simple English.
```

| What I wanted | Formula suggested by AI | Worked when I tested it? (Y/N) | My fix if it failed |
|---------------|-------------------------|-------------------------------|---------------------|
| Total sales per region | =SUMIF($B$2:$B$21,F2,$D$2:$D$21)  |Yes  | No correction needed |
| Average sales per region |=AVERAGEIF($B$2:$B$21,F2,$D$2:$D$21)  |Yes  | No correction needed |
| Total sales per month | =SUM(D2:D21) | Yes | No correction needed |

## Part C: Trend summary
### AI trend summary (paste output)

### Two numbers verified by hand
| Number | AI said | My calculation (show working) | Match? |
|--------|---------|------------------------------|--------|
| 1 |169,000 | 50,000 + 15,000 + 25,000 + 55,000 + 24,000 = 169,000| Yes |
| 2 |111,000  |20,000 + 12,000 + 45,000 + 21,000 + 13,000 = 111,000  |Yes  |

### Insight check
All four regional sales totals are supported by the dataset.

The average sales calculations are based on five records per region.

The dataset shows sales differences but does not prove why those differences occurred.

No unsupported causes were included in the trend summary.

## Screenshots
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/d0a6d30e-4e98-46af-b641-9782b3c758bb" />
## Spreadsheet Analysis
[clean_sales_dataset.csv](https://github.com/user-attachments/files/36583030/clean_sales_dataset.csv)

## All checked numbers matched? Yes.

Both manually verified regional totals matched the Google Sheets formula results.

## Honest conclusion

AI helped me understand spreadsheet formulas and identify sales trends. I verified the regional totals manually before accepting the results. I learned that AI can support data analysis, but calculations and insights should always be checked against the original dataset.
