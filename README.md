🧹 Mini Project 2: Automated Data Cleaning Pipeline
Project Goal: Real-world telecom data is rarely clean. It often contains duplicates, format errors, and missing values that break downstream analysis. This project simulates a "dirty" sales log from Telepy Networks and uses Python to automate the cleaning process, ensuring data integrity for the finance team.

Key Technical Tasks:

Data Injection: Generated a synthetic "messy" dataset containing mixed date formats, string-contaminated integers (e.g., $999), and duplicate entries.

Automated Cleaning:

Normalization: Standardized inconsistent string casing (e.g., alice → Alice).

Type Casting: Converted currency strings to floating-point numbers for calculation.

Error Handling: Used errors='coerce' to safely handle and isolate invalid date entries without crashing the pipeline.

Reporting: Filtered high-value transactions (> $600) and exported a clean CSV report for stakeholders.

Here is the README.md update for your Data Cleaning project.

Since this is a new project, you can either create a new repository (e.g., Telepy-Data-Cleaning) or add this to your existing portfolio as a second section. I've written this to sound like an automation engineer solving a data integrity problem.

🧹 Mini Project 2: Automated Data Cleaning Pipeline
Project Goal: Real-world telecom data is rarely clean. It often contains duplicates, format errors, and missing values that break downstream analysis. This project simulates a "dirty" sales log from Telepy Networks and uses Python to automate the cleaning process, ensuring data integrity for the finance team.

Key Technical Tasks:

Data Injection: Generated a synthetic "messy" dataset containing mixed date formats, string-contaminated integers (e.g., $999), and duplicate entries.

Automated Cleaning:

Normalization: Standardized inconsistent string casing (e.g., alice → Alice).

Type Casting: Converted currency strings to floating-point numbers for calculation.

Error Handling: Used errors='coerce' to safely handle and isolate invalid date entries without crashing the pipeline.

Reporting: Filtered high-value transactions (> $600) and exported a clean CSV report for stakeholders.

Code Snippet (Cleaning Logic):

# Example of vectorised string cleaning
df_clean['Price'] = df_clean['Price'].astype(str).str.replace('$', '').astype(float)
df_clean['Customer_Name'] = df_clean['Customer_Name'].str.strip().str.title()

Outcome: The script successfully reduced the raw dataset to unique, validated records and calculated total revenue, demonstrating how Python can replace manual Excel work for large-scale data processing.
