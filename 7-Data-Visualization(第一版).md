# 7.1 ESG_score Dashbaord
## 7.1.1 Purpose:
This notebook helps visualize a company’s total ___ESG score___ using a gauge chart, making it easier for users to quickly assess the company’s ESG performance. The categorization into different ESG levels further aids in evaluating how well a company is performing in terms of sustainability and governance.Preparation
## 7.1.2 Steps
### Data Import:  
The fetch_data() function loads ESG data and extract the latest ___ESG score___ from the dataset. The total ESG score is obtained from the Total Score column in the dataset. This score is crucial for determining the company’s overall ESG rating.
### Gauge Chart:
Generates a gauge chart to visualize the total ESG score by defining create_gauge() function. The chart uses different color bands to represent score ranges, such as white for low scores, light green for mid-range, and green for high scores.
### Dash Application:
The application consists of a gauge chart that dynamically displays the ESG score. An input component (dummy-input) is used to trigger updates, though it remains hidden during execution.
![image](https://github.com/user-attachments/assets/0dde6960-9b5e-413e-ae3c-b5f3cb498e16)

# 7.2 Ring Charts
## 7.2.1 Environment Score
### Purpose:
This notebook visualizes the Environmental (E) score of a company using a doughnut chart. The E score represents the company's performance in the environmental aspect of its ESG (Environmental, Social, and Governance) metrics. This visualization helps stakeholders quickly assess the environmental sustainability of the company.
### Data Import:
The fetch_data() function loads ESG data from the company_esg_score.xlsx file. The dataset contains various ESG metrics, including the environmental score (E Score).
Environmental Score Calculation:
The environmental score (e_score) is extracted from the dataset, and the remaining score is calculated by subtracting the current E score from a maximum value of 33.53.
Doughnut Chart Creation:
The create_doughnut_chart() function generates a doughnut chart to visualize the environmental score. The chart shows the environmental score as a portion of the circle, with the remainder representing the unused score.
The chart is created using Plotly’s go.Pie() function with a hole in the middle to create the doughnut effect.
Dash Application:
The Dash app layout consists of a dcc.Graph() component, which displays the doughnut chart visualizing the environmental score.
The app is interactive, allowing users to view the E score in a clear and visually appealing format.
Running the Application:
The Dash app runs on localhost:8066, where users can interactively explore the environmental score.


## 7.2.2 Social Score: Doughnut Chart Visualization
### Purpose:
This notebook calculates and visualizes the Social (S) score of a company using a doughnut chart. The social score is derived from the dataset and is displayed interactively in a Dash web application.
### Data Import:
The fetch_data() function loads the ESG data from the company_esg_score.xlsx file, extracting relevant information, including the social score (S Score).
Social Score Calculation:
The social score is obtained from the S Score column, and the remaining score is calculated by subtracting the social score from a maximum value (45.90).
These values are used to create the doughnut chart.
Doughnut Chart Creation:
The create_doughnut_chart() function creates a doughnut chart to visualize the social score.
The chart displays the social score as a portion of the circle, with the remainder representing the unused score.
The chart is created using Plotly’s go.Pie() function, with the hole size set to 0.5.
Dash Application:
The Dash app displays the doughnut chart of the social score.
The app layout contains a dcc.Graph() component to render the doughnut chart.
Running the Application:
The app runs on localhost:8067 and visualizes the social score and its relative proportion in a doughnut chart.

## 7.2.3 Governance Score: Doughnut Chart Visualization
### Purpose:
This notebook calculates and visualizes a company's governance score using a doughnut chart. The governance score is extracted from the dataset and displayed interactively in a Dash web application.
### Steps
Data Import:
The fetch_data() function loads the ESG data from the company_esg_score.xlsx file.
The dataset contains various ESG scores, including the specific governance score (G Score).
2.Governance Score Calculation:
The governance score is extracted from the G Score column in the dataset. The remaining score is computed by subtracting the current governance score from a maximum value (20.57).
These values are then used to create the doughnut chart.
3.Doughnut Chart Creation:
The create_doughnut_chart() function generates a doughnut chart to visualize the governance score.
The chart displays the governance score as a portion of the circle, with the remainder representing the unused score.
The go.Pie() function is used to create the doughnut chart, with the hole size set to 0.5 to give it a ring-like appearance.
4.Dash Application:
The Dash app consists of a single doughnut chart, which visualizes the governance score and its complement.
The app layout contains a dcc.Graph() component that renders the doughnut chart.
5.Running the Application:
The app runs on localhost:8068 and allows users to view the governance score and its relative proportion.

# 7.3 Bar chart
## 7.3.1 Purpose
This notebook focuses on visualizing ESG (Environmental, Social, and Governance) indicators using a bar chart. The data is loaded from an Excel file containing ESG scores for various companies, and a Dash web application is used to display the charts interactively.
## 7.3.2 Key Components
1.Data Import:
The fetch_data() function reads an Excel file (company_esg_score.xlsx) containing ESG scores for different companies.
The data is loaded into a DataFrame for further processing.
2.Indicators:
The notebook defines three categories of ESG metrics:
Environmental: e_metrics, including emission intensities, energy consumption, and water intensity.
Social: s_metrics, including employee training hours, satisfaction rate, turnover, and fatalities.
Governance: g_metrics, including board independence, women in leadership, etc.
3.Bar Chart Creation:
The create_bar_chart() function generates a bar chart to visualize ESG indicators:
It creates separate bars for environmental, social, and governance metrics.
Each metric is represented by a bar, and the bars are grouped by category (E, S, G).
4.Dash Application:
A Dash app is created, with the layout containing a header and the bar chart.
The dcc.Graph() component is used to display the bar chart.
5.Running the Application:
The application runs on a local server (localhost:8069) and displays the ESG indicators in an interactive bar chart format.
Purpose:
This notebook helps visualize how companies perform across different ESG dimensions. It allows users to compare companies' scores on environmental, social, and governance factors and gain insights into their ESG performance.

# 7.4 Interactive Bar Chart and table
## Purpose
This notebook allows users to interactively visualize ESG (Environmental, Social, and Governance) indicators using bar charts. It enables the selection of different ESG metrics, which are dynamically updated based on the user's input.
## Key Components:
1.Data Import:
The fetch_data() function loads the ESG data from the company_esg_score.xlsx file, similar to other notebooks, and makes the data available for visualization.
2.ESG Metrics:
The notebook defines three categories of ESG metrics:
Environmental: e_metrics
Social: s_metrics
Governance: g_metrics
These metrics are displayed in dropdown menus for user selection.
3.Dash Application:
The application allows users to select different ESG indicators from the dropdown menus. Based on these selections, the bar chart updates dynamically to show the scores for the selected metrics.
4.Interactive Features:
Users can select multiple metrics from the dropdowns (for Environmental, Social, and Governance categories).
The app also generates a table displaying the selected metrics and their corresponding scores.
The bar chart is grouped by metric category (E, S, G), with each category displayed in different colors (light green for environmental, light blue for social, and green for governance).
5.Bar Chart Creation:
A grouped bar chart is created using Plotly’s go.Bar() function, where each bar represents the score for a specific ESG metric.
The layout of the chart is customized, including axis titles, colors, and font style.

# 7.5 Worldmap
## 7.5.1 Static worldmap
Overview:
This notebook provides a static world map visualization using matplotlib and geopandas, highlighting specific countries (such as China, the USA, and Singapore) by displaying them in a different color. The map is used to visually emphasize geographical data for analysis.
Key Components:
1.Data Import:
The notebook uses geopandas to load world and country-level shapefiles for plotting geographical data. These shapefiles contain the outlines of countries and regions across the world.
2. Static Map Creation:
The notebook uses matplotlib to plot a world map with specific countries highlighted. The countries China, the USA, and Singapore are shown in pale green, while all other countries are displayed in white.
The plot is created using geopandas for the world map and matplotlib for visualization.
3.Customization:
The map's axis is turned off for a cleaner visualization. The countries are highlighted using a custom color palette.
The map uses a simple color scheme: countries of interest are highlighted in pale green, and the rest are in white with light gray borders.
4.Static Visualization:
Unlike the interactive map in the previous notebook, this map is static. It is meant to display specific countries in a geographic context, with the ability to emphasize certain regions.
5.Running the Application:
The map is displayed statically using matplotlib. The notebook generates and shows the map directly within the notebook interface.
Purpose:
This notebook is designed to provide a simple static map visualization that highlights specific countries. It is useful for presentations or analyses that need to emphasize specific geographical locations without requiring user interaction. The use of geopandas and matplotlib allows for efficient static map generation.

## 7.5.2 Interactive worldmap
### Purpose
This notebook provides an interactive world map visualization using Plotly, highlighting specific countries (China and the USA) with a different color to showcase geographical data. The map is rendered with a focus on visualizing data on a global scale.
### Key Components
1.World Map Visualization:
oThe notebook uses Plotly’s go.Choropleth() to create a choropleth map. This map visualizes countries with a color scale that highlights specific regions of interest.
In this case, the countries China (CHN) and the United States (USA) are highlighted in light green, while other countries are displayed in white.
2.Customization:
The map’s layout is customized with a natural earth projection, showing land, lakes, coastlines, and countries. The colors are set to emphasize the selected countries, and the map background is set to white for clarity.
3.Geo Layout:
The layout settings define the visual properties of the map, such as land and lake color, country borders, and the projection type.
4.Interactivity:
The map is interactive, allowing users to zoom in and explore different countries. Although this specific version highlights only China and the USA, the map can be extended to include more countries or display additional data dynamically.



# 7.6 Summary and customized suggestions
## 7.6.1 Purpose:
This notebook generates customized recommendations based on the ESG (Environmental, Social, and Governance) performance of a company. The app analyzes the company's scores in these areas and provides tailored suggestions for investors, regulatory agencies, and company management.
## 7.6.2 Key Components:
1.Data Import:
The fetch_data() function loads the ESG data from the company_esg_score.xlsx file, extracting scores for environmental, social, and governance aspects.
2.Score Comparison:
The notebook compares the company’s scores (Environmental, Social, Governance) with industry averages. Based on these comparisons, different recommendations are generated for each stakeholder group (investors, regulatory agencies, and company management).
3.Generating Recommendations:
A series of conditional statements are used to evaluate the company’s ESG performance and provide relevant suggestions:
Environmental, Social, and Governance Scores: If a company’s score is higher or lower than industry averages, specific recommendations are made.
Investor Recommendations: Based on the company’s ESG performance, suggestions are made to investors on whether the company is a sustainable investment.
Regulatory Recommendations: Recommendations for regulatory agencies are generated based on the company’s performance in governance, environmental, and social aspects.
Company Recommendations: Advice for company management on improving specific ESG practices.
4.Dash Application:
The Dash app layout includes text areas where recommendations for each stakeholder group are displayed:
Investor, regulatory agency, and company management suggestions are shown in separate text fields.
The app uses dcc.Textarea components to display the generated recommendations in a readable format.


# 7.7 other options
## 7.7.1 Stock price line chart
### Purpose:
This notebook provides a visualization of a company's stock price over the past year. It uses data fetched from Yahoo Finance and displays the stock price trends using a line chart in a Dash web application.
### Key Components:
1.Data Import:
The get_stock_data() function uses the yfinance library to fetch stock price data for a given company ticker (e.g., "AAPL" for Apple) over the past year.
The stock price data is returned in the form of a DataFrame, containing information such as the stock’s closing price and date.
2.Stock Price Plot:
The plot_stock_price() function generates a line chart using Plotly’s go.Scatter() to plot the stock’s closing price over time.
The chart is customized with titles for the x-axis (Date) and y-axis (Stock Price), and the background is set to white for clarity.
3.Dash Application:
The Dash app includes an input box where users can enter a company’s stock ticker symbol (e.g., "AAPL").
The app displays a line chart showing the stock price time series for the selected company.
4.Interactive Features:
The app is interactive: when the user enters a new ticker symbol, the stock price chart is updated to reflect the new company's stock price over the past year.

## 7.7.2 horizontal bar chart 
### Overview:
This notebook creates a horizontal bar chart to visualize the total Environmental (E), Social (S), and Governance (G) scores of a company. It helps in comparing the overall performance across the three major ESG categories.
### Data Import:
The fetch_data() function loads ESG data from the company_esg_score.xlsx file, extracting scores for Environmental, Social, and Governance factors.
Score Calculation:
The e_score, s_score, and g_score are extracted from the dataset, representing the latest scores in the Environmental, Social, and Governance categories.
3.Horizontal Bar Chart Creation:
A horizontal bar chart is generated using Plotly's go.Bar() function. This chart visually represents the E, S, and G scores side by side for easy comparison.
4.Dash Application:
The Dash app layout contains a dcc.Graph() component to render the horizontal bar chart. This makes it interactive, allowing users to view and compare the scores for the different ESG categories.


## 7.7.3 Polar chart
### Purpose:
This notebook generates polar charts to visualize individual ESG indicators within each category (Environmental, Social, and Governance). These charts provide a more detailed, radial view of the metrics in each category.
### Data Import:
The fetch_data() function loads ESG data from the company_esg_score.xlsx file and retrieves scores for individual indicators across the Environmental, Social, and Governance categories.
### Indicators:
Environmental: Includes emission intensities, water intensity, and waste generated.
Social: Includes employee turnover, satisfaction rates, and company donations.
Governance: Includes board independence and women in leadership roles.
### Polar Chart Creation:
The create_polar_chart() function generates polar charts for each category (E, S, G) using Plotly's go.Scatterpolar() function. These charts display each indicator as a radial plot, helping users compare metrics within each category.
### Dash Application:
The Dash app layout includes a set of polar charts for the ESG categories, making it easy for users to visually explore the individual metrics for each category.Each polar chart is updated dynamically based on the user’s selection of metrics.

