# Analyzing Motorcycle Part Sales

An exploratory data analysis of wholesale revenue for a motorcycle parts
retailer operating three warehouses. Using SQL inside a Jupyter notebook, the
analysis calculates **net revenue by product line, month, and warehouse** for
wholesale orders placed between June and August 2021.

![Parked motorcycle](motorcycle.jpg)

## Business Problem

The board of directors wants to understand how wholesale revenue varies by
product line across months and warehouses. Payment methods carry different
processing fees, so gross order totals overstate actual revenue. The goal is to
report net revenue so the board can compare product lines and locations on a
like-for-like basis.

## Dataset

`sales.csv` contains 1,000 orders with no missing values.

| Column | Type | Description |
| --- | --- | --- |
| `order_number` | string | Unique order identifier |
| `date` | date | Order date (June–August 2021) |
| `warehouse` | string | Fulfilling warehouse: `North`, `Central`, or `West` |
| `client_type` | string | `Retail` or `Wholesale` |
| `product_line` | string | Category of motorcycle part |
| `quantity` | integer | Units ordered |
| `unit_price` | float | Price per unit (USD) |
| `total` | float | Gross order value (USD) |
| `payment` | string | `Credit card`, `Transfer`, or `Cash` |
| `payment_fee` | float | Processing fee as a fraction of `total` |

The dataset covers 775 retail and 225 wholesale orders across six product
lines: braking system, electrical system, engine, frame & body, miscellaneous,
and suspension & traction.

## Methodology

Only wholesale orders are included. Net revenue is gross revenue less the
payment processing fee:

```text
net_revenue = total × (1 − payment_fee)
```

Results are grouped by product line, month, and warehouse:

```sql
SELECT
    product_line,
    monthname(CAST(date AS DATE)) AS month,
    warehouse,
    SUM(total * (1 - payment_fee)) AS net_revenue
FROM Sales
WHERE client_type = 'Wholesale'
GROUP BY product_line, month, warehouse
ORDER BY net_revenue, month, warehouse;
```

Analysis is performed with DuckDB via the `ipython-sql` extension, loading
`sales.csv` into an in-memory `Sales` table.

## Results

Wholesale net revenue totals **$158,045.91** for the period.

| Product line | Net revenue (USD) |
| --- | ---: |
| Frame & body | 39,083.11 |
| Suspension & traction | 37,912.32 |
| Braking system | 22,899.59 |
| Electrical system | 21,536.87 |
| Engine | 21,023.69 |
| Miscellaneous | 15,590.33 |

Frame & body and suspension & traction account for roughly half of all
wholesale net revenue. The grouped output (product line × month × warehouse)
is produced by the notebook's final query.

## Repository Structure

```text
.
├── notebook.ipynb   # Data loading, validation, exploration, and analysis
├── sales.csv        # Raw sales transactions
├── motorcycle.jpg   # Cover image used in the notebook
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook or JupyterLab

### Installation

```bash
pip install jupyter duckdb duckdb-engine ipython-sql pandas
```

### Running the Analysis

1. Clone the repository and enter the project directory.
2. Launch Jupyter:

   ```bash
   jupyter notebook notebook.ipynb
   ```

3. Run all cells from top to bottom. The notebook creates an in-memory DuckDB
   database, loads `sales.csv`, validates the schema and summary statistics, and
   executes the net revenue query.

> The notebook resolves `sales.csv` relative to the project root, so run it
> from the repository directory.

## Tools Used

- **Python** — analysis environment
- **DuckDB** — in-memory analytical SQL engine
- **ipython-sql** — `%sql` / `%%sql` magics with Pandas output
- **Pandas** — tabular query results
- **Jupyter Notebook** — reproducible narrative analysis

## License

No license has been specified for this project.
