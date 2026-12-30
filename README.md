# Capstone 3: EmporiUm West Region Sales Analysis

A Power BI report on EmporiUm’s West region sales, Colorado stores and Online Sales, 2022–2025.

**Video walkthrough:** [add link]

## Report pages

1. **Sales Overview:** total sales, growth, monthly trend and Colorado vs online share
2. **Products and Top Books:** sales by category and the top 10 general-audience books with authors

## Data preparation

- Combined store and online sales into one table
- Took categories from the product list, since the store sales categories had 53,282 `#N/A` values
- Standardized state names and built dates for online sales
- Matched authors from the book list, fixing two title mismatches
- Kept repeated online rows: without order IDs, they may be real purchases

## Files

- `mcguckin_capstone3.pbix`: Power BI report
- `Capstone3_Sample_Sales.xlsx`: sales data
- `book list.txt`: general book titles and authors

**Tools:** Power BI, Power Query, DAX, GitHub
