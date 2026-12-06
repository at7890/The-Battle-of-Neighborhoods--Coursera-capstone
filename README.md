# The Battle of the Neighborhoods – London Neighborhood Clustering

## Project Overview

This Data Science and Machine Learning project focuses on identifying the safest borough in London based on historical crime statistics and exploring its neighborhoods using geographical data and venue information.

The project analyzes London crime data, identifies Kingston upon Thames as the selected borough, explores its 15 neighborhoods, and applies K-Means Clustering to group neighborhoods based on their common venues and nearby amenities.

The objective is to help people, particularly expatriates and individuals planning to relocate to London, make informed decisions when selecting a neighborhood.

## Project Objectives

- Analyze crime statistics across London boroughs.
- Identify the borough with the lowest recorded crime.
- Explore neighborhoods in Kingston upon Thames.
- Identify the 10 most common venues in each neighborhood.
- Apply K-Means clustering to group similar neighborhoods.
- Visualize geographical locations and neighborhood clusters.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- BeautifulSoup
- Requests
- Folium
- Geopy
- Foursquare API
- Jupyter Notebook

## Dataset & Data Sources

The project uses three primary data sources:

**1. London Crime Dataset (Kaggle)**
- Crime statistics from 2008 to 2016.
- Crime categories and subcategories.
- Borough-wise crime records.

**2. London Borough Information (Wikipedia)**
- Information about 33 London boroughs.
- Population and geographical area.
- Borough classification and coordinates.

**3. Kingston upon Thames Neighborhood Dataset**
- 15 neighborhood names.
- Borough information.
- Latitude and longitude coordinates.

## Methodology

### 1. Data Collection and Preprocessing
- Collected London crime statistics.
- Selected crime records from 2016.
- Aggregated crime counts by borough.
- Scraped London borough information using BeautifulSoup.
- Merged datasets using borough names.
- Prepared neighborhood geographical information.

### 2. Exploratory Data Analysis (EDA)
- Analyzed crime distribution across London.
- Compared boroughs with the highest and lowest recorded crimes.
- Generated statistical summaries.
- Visualized crime categories using Matplotlib.

### 3. Geographical Analysis
- Obtained neighborhood coordinates using geocoding.
- Visualized 15 neighborhoods using Folium.
- Explored nearby venues within a 500-meter radius.
- Retrieved venue information using the Foursquare API.

### 4. Feature Engineering
- Applied One-Hot Encoding to venue categories.
- Grouped venue data by neighborhood.
- Calculated average venue frequencies.
- Identified the 10 most common venues for each neighborhood.

### 5. Machine Learning – K-Means Clustering

Applied K-Means, an unsupervised machine learning algorithm, to identify neighborhoods with similar venue characteristics.

Clustering Configuration:
- Algorithm: K-Means
- Number of Neighborhoods: 15
- Number of Clusters: 5
- Learning Type: Unsupervised Machine Learning

## Results & Findings

The analysis identified Kingston upon Thames as the selected borough for further neighborhood exploration.

The 15 neighborhoods were grouped into five clusters.

**Cluster 1:** The largest cluster, containing 9 neighborhoods, with common venues including restaurants, pubs, cafes, supermarkets, and stores.

**Cluster 2:** One neighborhood featuring restaurants, golf courses, and wine shops.

**Cluster 3:** One neighborhood featuring train stations, restaurants, and furniture shops.

**Cluster 4:** Two neighborhoods featuring parks, gyms, bus stops, restaurants, electronics stores, and soccer fields.

**Cluster 5:** One neighborhood featuring grocery shops, bars, restaurants, furniture shops, and department stores.

## Key Skills Demonstrated

- Data Collection and Cleaning
- Exploratory Data Analysis
- Data Visualization
- Web Scraping
- Geospatial Data Analysis
- Feature Engineering
- Unsupervised Machine Learning
- K-Means Clustering
- Python Programming
- API Integration

## Future Improvements

- Integrate updated London crime statistics.
- Include housing prices and cost-of-living information.
- Analyze public transportation accessibility.
- Incorporate population density and demographic data.
- Experiment with additional clustering algorithms.
- Develop an interactive neighborhood recommendation application.

## Installation & Usage

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/London-Neighborhood-Clustering.git
```

### Navigate to the Project Directory

```bash
cd London-Neighborhood-Clustering
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn folium beautifulsoup4 requests geopy jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

Note: The original datasets and valid Foursquare API access may be required to reproduce the analysis.

## Data Limitations

The crime analysis is based on historical 2016 data and does not represent current crime conditions. The project primarily considers recorded crime statistics and nearby venues, while other factors such as housing costs and current quality-of-life indicators are not fully included.

## Author

Software Engineer | BS Computer Science Graduate | Aspiring AI Researcher

Interested in Artificial Intelligence, Machine Learning, Deep Learning, Data Science, and Computer Vision.

Currently exploring advanced technologies and research opportunities in Artificial Intelligence.

---

If you find this project useful, feel free to star the repository.

Built with Python, Data Science, and Machine Learning.
