# Step 1: Data Exploration

In this section, we explore the dataset to understand its structure, check for missing values, and get summary statistics.
# Step 2: Basic Data Analysis

In this section, we analyze the dataset to identify trends such as:
- Average ticket price per airline
- Average ticket price by class
- Average duration of flights by airline and class
- Flight counts by source and destination cities
# Step 3: Visualizations

In this section, we create visualizations to better understand the dataset.  
We will plot:
- Distribution of ticket prices
- Average price by airline
- Flight duration by class
- Correlation heatmap of numeric variables
# Step 4: Findings & Observations

Based on the data exploration and visualizations, we can make the following observations:

1. **Ticket Prices Distribution**
   - Most ticket prices are concentrated at lower ranges.
   - However, there are some very high-priced tickets (outliers), especially in Business class.

2. **Average Ticket Price by Airline**
   - Some airlines (e.g., Air India, Vistara) tend to have higher average ticket prices compared to low-cost carriers like AirAsia and SpiceJet.
   - This suggests a difference in pricing strategy between premium and budget airlines.

3. **Flight Duration by Class**
   - Economy and Business flights have similar durations since class does not affect travel time.
   - The difference in ticket pricing is therefore driven by service level, not duration.

4. **Correlation Heatmap**
   - There is a strong positive correlation between **price** and **class** (Business tickets are more expensive).
   - Duration has a weaker relationship with price, but longer flights tend to cost more.
   - Days left before departure is negatively related to price (flights booked closer to the departure date are more expensive).

---

## ✅ Conclusion
- The dataset provides useful insights into airline pricing.
- Ticket prices vary widely depending on **airline**, **class**, and **booking window**.
- Visualizations confirm that premium airlines and Business class flights charge higher fares.
- Booking earlier (more days left) could help passengers get cheaper flights.

