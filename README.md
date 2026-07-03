# Analytics_BikeShare
A simple yet effective case study about Cyclistic, a fictional bike-share company in Chicago. 

# Introduction
Cyclistic, a bike-share organization that features >5,800 bicyles and 600 docking stations, offers various of pricing plans:
- Casual riders: single-ride passes and full-day passes, later referred as **Customers**
- Annual memberships: user registered annually, later referred as **Subscribers**.

# Business Problem
To improve business performance and maximize the number of annual memberships, Analytics team need to provide insights and understandings
about how casual riders and annual memberships differ from each other. Then followed up with some recommendations for marketting strategies.

# Dataset & License
- Data source can be found at https://divvy-tripdata.s3.amazonaws.com/index.html
- Data source has been made available by **Motivate International Inc.** under this license https://divvybikes.com/data-license-agreement .

# Tools used
- Excel: cleaning, formatting and visualizing data
- GitHub: publishing and sharing case study.

# EDA & Cleaning
- Some ride trips only have _Trip start time_, missing _Trip end time_ due to users' immediate cancelation after booking.
- In a later analysis about _Customer age_, some records are filled with invalid _Birth year_ (1000~1900, even blank).
- For the most accurate analysis result, these anomalies are excluded.

# Visualizations
To highlight the differences between **Customer** and **Subscribers** habit, this case study used the combination of line, bar and pie charts.

# Key findings
- **Customers** have higher usage at weekends, while lower during weekdays. Mostly are long-distance rides.
- **Subscribers** have higher usage during weekdays, but decrease significantly at weekends. Mostly are short-to-medium-distance rides. 
- **Customers** ages are mostly between the ages of 20 and 40, which have higher chances of using social networks as habit.

<img width="1017" height="542" alt="image" src="https://github.com/user-attachments/assets/0cd6160b-8b53-43dc-add3-8efe6e6e2de6" />


# Recommendations
- Membership should include special offers/discounts at weekends
- Membership should also include snack/beverage vouchers for long-distance riders
- Promotion campaign and advertisement should be available on social networks and digital media.

# Files included
- Excel file contains the Pivot table of cleaned data, along with visualizations by user types and by usage over years
- PDF file contains the detailed case study slideshow regarding Cyclistic.
