# Tourism and Travel Bookings Analysis

An exploratory data analysis (EDA) project using Python to clean, transform, and visualize a dataset of 2,000 tourism and travel bookings[cite: 1]. 

## Project Overview
This notebook walks through a complete data preprocessing and exploratory analysis pipeline on travel booking records (`Piu_Dey.xlsx`), focusing on trip durations, booking channels, package types, travel classes, and customer feedback scores[cite: 1].

## Dataset Features
The dataset contains **2,000 rows** and **9 columns**:
* `Booking_ID` — Unique identifier for each booking
* `Travel_Month` — Month of travel
* `Booking_Channel` — Channel used to book (`Agent`, `Mobile App`, `Walk-in`)
* `Destination_Type` — Category of destination (e.g., `Religious`, `Heritage`, `Adventure`, `Hill Station`, `Beach`)
* `Package` — Package tier (`Budget`, `Luxury`)
* `Travel_Class` — Travel class (`Economy`, `Premium`)
* `Feedback_Score` — Numerical customer feedback rating
* `Travellers` — Number of travellers per booking
* `Trip_Days` — Duration of the trip in days[cite: 1]

## Key Steps & Methodology
1. **Data Cleaning & Imputation**
   * Identified missing values across `Destination_Type`, `Travel_Class`, `Feedback_Score`, `Travellers`, and `Trip_Days`.
   * Imputed missing numerical values (`Trip_Days`, `Travellers`, `Feedback_Score`) using the **median**.
   * Imputed missing categorical values (`Booking_Channel`, `Package`, `Travel_Class`) using the **mode**.
   * Checked and removed duplicate records (reducing the previewed dataset to 1,900 unique rows).
2. **Feature Engineering & Aggregation**
   * Filtered bookings with above-median trip durations (`high_trip`, 868 bookings with `Trip_Days` > 12).
   * Created a new metric, **`Total_Traveller_Days`** (`Travellers * Trip_Days`), to measure overall booking volume.
   * Calculated the average number of travellers grouped by `Booking_Channel` (`Walk-in`: ~5.55, `Mobile App`: ~5.53, `Agent`: ~5.37).
3. **Data Visualization**
   * **Histogram:** Distribution of `Trip_Days`.
   * **Box Plot:** Distribution of `Travellers` across different `Booking_Channel` categories.
   * **Bar Plot:** Median `Feedback_Score` by `Package` type (`Budget`: 6.08, `Luxury`: 6.08).
   * **Strip Plot:** Spread of `Feedback_Score` by `Travel_Class`.[cite: 1]

## Tech Stack
* **Python 3** (Google Colab)
* **Pandas** & **NumPy** — Data manipulation and numerical operations
* **Matplotlib** & **Seaborn** — Data visualization[cite: 1]
