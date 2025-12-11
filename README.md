# Apartment Rent OLAP

Data warehouse & OLAP project for the course **Kho dữ liệu và OLAP – IS217.Q13** at UIT (VNU-HCM).  
The project builds a complete analytical pipeline for an **apartment rental dataset**: from data cleaning, ETL and data warehouse design, to OLAP cubes, dashboards, and data mining models.

---

## 1. Dataset

- **Name:** Apartment Rent Data  
- **Domain:** Rental apartment listings in the United States  
- **Size:** 100,000 rows, 22 attributes
- **Time range:** 07/12/2018 – 26/12/2019  
- **Source:** Public dataset on Kaggle  

Main attribute groups:

- Property characteristics: bedrooms, bathrooms, square_feet  
- Location: cityname, state, latitude, longitude  
- Pricing: price, price_type (Monthly / Weekly)  
- Policies & metadata: pets_allowed, fee, has_photo, source, category, time, amenities list, etc.

---

## 2. Project Goals

1. Build a **data warehouse** for apartment rentals following a **snowflake schema**. 
2. Implement **ETL with SSIS** to clean and load data from CSV into the warehouse. 
3. Design **OLAP cubes in SSAS**, define measures, hierarchies, and MDX queries to answer 15 business questions. 
4. Build interactive **dashboards** with:
   - **Power BI**
   - **Google Looker Studio (Data Studio)** 
5. Apply **Data Mining** (Random Forest, XGBoost, KNN) to classify rent price levels and compare model performance. 

---

## 3. Tech Stack

- **Database:** Microsoft SQL Server  
- **ETL:** SQL Server Integration Services (**SSIS**)  
- **OLAP / Cubes:** SQL Server Analysis Services (**SSAS**)  
- **Reporting & Dashboards:**  
  - Microsoft **Power BI**  
  - **Google Looker Studio** (Google Data Studio)
- **Data Mining & Preprocessing:** Python (scikit-learn, XGBoost, etc.) 

---

## 4. Data Warehouse Design

The warehouse is centred on a **Fact_RentListing** fact table and several dimension tables:

- **Fact_RentListing**
  - Measures: `Price`, `SquareFeet`, `PricePerSqft`, `HasPhoto`, `FeeFlag`, …  
  - Foreign keys: `DateSK`, `LocationSK`, `PropertySK`, `PriceTypeSK`, `PetPolicySK`, `SourceSK`, `CategorySK`  

- **Dim_Date** – Year, Quarter, Month, Day, with `DateSK` (yyyymmdd) as surrogate key
- **Dim_Location** – CityName, State, Latitude, Longitude   
- **Dim_Property** – Bedrooms, Bathrooms 
- **Dim_PriceType** – PriceType (Monthly, Weekly) 
- **Dim_PetPolicy** – PetsAllowed (Cats, Dogs, Both, None) 
- **Dim_Source** – SourceName (listing platform)
- **Dim_Category** – CategoryPath (listing category)
- **Dim_Amenity** – AmenityName (Gym, Pool, AC, …)  
- **Bridge_ListingAmenity** – bridge table for the many-to-many relation between listings and amenities.

---

## 5. OLAP & Analytical Queries

The OLAP cube supports at least **15 analytical questions**, for example: 

- Total number of listings by category (roll-up on `CategoryPath`)  
- Average rent by number of bedrooms  
- Average square feet by state  
- Top 10 cities with highest average rent  
- Most frequent amenities and their associated price levels  
- Pivot analyses by `PetsAllowed`, `PriceType`, `Source`, bathrooms/bedrooms, etc.  

Queries are implemented using:

- SSAS Cube Browser  
- Excel PivotTable  
- MDX scripts  

---

## 6. Dashboards

### 6.1 Power BI Reports  

1. **Top 5 states with highest average rent in 2019**, including quarterly trend.  
2. **Top amenities** with analysis of average rent and average area.  
3. **Cheapest listing sources** with information about area, pet policy, and property type.  

### 6.2 Looker Studio Reports  

1. **Top 5 cheapest apartment types** (average rent, by month in 2019).  
2. **Amenities attached to listings with the lowest average rent**, with price type.  
3. **Cheapest listing sources** including price, area, pet policy, and structure.  

---

## 7. Data Mining Module

Goal: **classify rent price into levels (low / medium / high)** and study key factors that influence pricing. 

Main steps:

1. Data cleaning, outlier handling, and feature engineering.  
2. Encoding categorical variables and train/test split.  
3. Training and evaluating three models:
   - **Random Forest Classifier**
   - **XGBoost Classifier**
   - **K-Nearest Neighbors (KNN)**  
4. Comparing models using metrics such as accuracy, precision/recall, and confusion matrix, then choosing the best model and interpreting feature importance.  

---

## 8. Repository Structure

> (May vary slightly depending on the final submission – this is the intended structure.)

- `Document/` – Full project report (`IS217Q13_23520843_23520462.docx`). 
- `Source/` – Source code and project files (Python notebooks, SSIS/SSAS solutions, etc.).  
- `Text_file_ the information of group/` – Group information, task assignment, and helper text files.  

---

## 9. How to Run

### Requirements

- Microsoft SQL Server + SQL Server Management Studio  
- Visual Studio with **SSIS** and **SSAS** extensions  
- Power BI Desktop  
- Google account for Looker Studio  
- Python 3 with common data science libraries (pandas, scikit-learn, xgboost, …)  

### Basic Steps

1. Restore / create the `Apartment_Rent_WH` database using the scripts in `Database_ warehouse database/`.
2. Open the SSIS project and run the ETL packages to load data from the CSV files in `Data/` into the warehouse tables. 
3. Open the SSAS project, deploy the cube, and process dimensions and measures.  
4. Open Power BI reports and Looker Studio dashboards, connect them to the warehouse (or exported views), then refresh data.  
5. Run the Python notebooks in `Source/` to reproduce data mining experiments.  

---

## 10. Authors

- **Võ Ngọc Hoàng Lân** – Student ID: 23520843  
- **Nguyễn Minh Hiển** – Student ID: 23520462 

Course: **Kho dữ liệu và OLAP – IS217.Q13**  
Instructor: **Đỗ Thị Minh Phụng**

---

## 11. Acknowledgements

We sincerely thank **Ms. Đỗ Thị Minh Phụng** for her guidance, feedback, and support throughout the project, as well as UIT and the Information Systems Faculty for providing the learning environment and tools used in this work. 
