# New Sales Model

Sales model after transformation:

<img width="1546" height="802" alt="image" src="https://github.com/user-attachments/assets/a4fc4c30-2926-458c-b340-d33192393fca" />


## Transformation setup
<img width="1264" height="359" alt="image" src="https://github.com/user-attachments/assets/4471c881-a66f-443b-8c4a-916c7f82b4dc" />

** All final tables are free from unimportant data, nulls, system data, inconsistent format

## Transformation process:
1. _measures: Table that contains basic calculations for KPIs, and important numbers that are basis for other calculations
- Created by adding blank tables and measures

2. dim_customer:
From old sales model, derive from CUST_MASTER table as main table, merge with tables: customer_contacts, user_details, Address, cities, regions

3. 
