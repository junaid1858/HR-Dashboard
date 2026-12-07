# HR Analytics Dashboard

A one-file HR analytics dashboard (May 2026). Upload an employee list as an Excel or CSV file, or load the built-in demo data, and it builds workforce analytics in the browser.

**Status:** finished early project, not under active development.

## What it shows

- **Headcount and workforce:** totals, employee type, department, division, business unit and the monthly joining trend
- **Demographics:** age, tenure, location, grade, religion and marital status
- **Gender diversity:** female ratio by department, grade and division
- **Cost and salary:** monthly payroll, average and median pay, and spreads by department, grade and division
- **Hiring trends:** joinings by month, department and employee type
- **Salary parity:** the gender pay gap by department, division and grade
- **Forecast and planning:** a 12-month headcount and payroll projection by department, with hiring need

## Data it expects

The file needs these columns: Department, Monthly Gross Salary, Gender, DOB, Grade, Joining Date, Employee Type, Location, Division and Business Unit. Salaries are in BDT.

## How to use it

Open `index.html` in a browser, then choose **Upload data** or **Demo data**.

The file is read inside the browser and is not sent anywhere. Even so, don't put real employee data into a public copy of the page. The page uses Chart.js, PapaParse and SheetJS, loaded from the internet, so it needs a connection.
