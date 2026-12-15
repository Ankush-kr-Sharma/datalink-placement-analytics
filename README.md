# DataLink Placement Analytics

A lightweight, interactive dashboard for exploring placement outcomes by branch and batch year. The dashboard uses generated sample data by default; all built-in records are fictional.

## Features

- Placement KPIs: student count, placement rate, average package, and highest package.
- Placement-rate charts by branch and offer counts by company.
- Filters for branch and batch year.
- Optional CSV upload to replace the sample data.
- Responsive layout with a soft cream theme.

## Use the dashboard

Open [`index.html`](./index.html) in a browser, or visit the [live dashboard](https://ankush-kr-sharma.github.io/datalink-placement-analytics/).

To load your own data, select all three CSV files together. They must use these column names:

- `students.csv`: `student_id`, `branch`, `batch_year`, `cgpa`
- `companies.csv`: `company_id`, `company_name`
- `offers.csv`: `student_id`, `company_id`, `package_lpa`

The dashboard runs entirely in the browser; it has no server or database.
