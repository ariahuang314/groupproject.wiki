# 6.1 Overview

The **ESGjoy System** is a web-based ESG (Environmental, Social, and Governance) analytics platform built using **HTML**, **Flask**, **MySQL**, and **Dash**. The system allows users to upload, view, and analyze ESG reports with a user-friendly interface. 

With different functionalities for distinct roles—**person**, **firm**, and **regulator**—the platform facilitates ESG data management and analysis through **registration**, **login**, **profile management**, and **interactive dashboards**.

# 6.2 Technologies Used

- **HTML**: For front-end structure, page design, and user interface elements.
- **Flask**: As the back-end web framework for handling requests, managing routes, and linking the front end with the back-end logic.
- **MySQL**: For data storage and management, storing user data, ESG reports, and role-specific information.
- **Dash**: For data visualization, providing interactive dashboards with ESG insights.

# 6.3 Project Structure

### 6.3.1 Main Application (`main.py`)
   - **Purpose**: The core application file, using session to receive front-end input and upload information, connecting NLP model, initializing the Flask app, setting up routing, and connecting the front end with MySQL.
   - **Key Functions**:
     - **User Registration**: Enables user sign-up with role specification (person, firm, regulator).
     - **Login/Logout**: Manages session-based authentication.
     - **Password Modification**: Allows users to securely update passwords.
     - **Role-Based Access Control**: Defines permissions for each role(person, firm and regulator), controlling content and accessible functionalities.
     - **Receiving and Passing Front-End Information**: Uses session
     - **Unified control whole system**: Launches NLP model, ESG score prediction, drawing dashboard and other functions.

### 6.3.2 Data Processing (`pdf_processing`)

- **Purpose**: Manages the upload and processing of PDF reports, converting unstructured ESG report data into structured formats for analysis.

- **Functions**:
  - **Text and Data Extraction**: Utilizes parsing techniques to extract relevant text, tables, and numerical data from uploaded PDF reports. This data may include ESG scores, sustainability metrics, and other relevant sections within the report.
  - **Data Structuring**: Cleans, organizes, and formats extracted data, transforming it into structured datasets suitable for visualization. This prepares the data for interactive dashboards, allowing for efficient analysis and comparison.
  - **Data Storage**: Processes extracted data and prepares it for secure storage in the database, facilitating future access and visualization in the platform's dashboards.

### 6.3.3 Dashboard Application (`dash_app`)

- **Purpose** : To provide interactive and dynamic data visualization using Dash and Plotly, allowing users to analyze ESG data through various charts and insights. This component acts as the main interface for data interpretation, helping users understand and evaluate ESG indicators in a visual format.

- **Components**:
    - **Charts** : Provides a wide range of visualizations such as ring charts, dashboards, bar charts, etc., to display key ESG data. This visual data represents indicators such as ESG scores, industry benchmarks, sustainability performance, and compliance rates. Interactive elements enable users to drill down to specific data points, compare metrics over time, and track ESG trends.

    - **Role Specific view** : Customizing the dashboard to give specific recommendations based on the user's role, whether as a person, company, or regulator:
        - **Person** : Showcases personalized ESG data and general insights that can be applied to an individual's environment.
        - **Company** : Shows company-specific ESG performance, benchmarked against industry standards, and progress towards achieving sustainability goals.
        - **Regulators** : presents a high-level overview of aggregate data across companies and provides tools to monitor compliance and identify trends across industries.

Each view has been customized to enhance the user experience, ensuring that relevant information can be accessed and acted upon according to the needs of each role.
<p align="center">
  <strong>Part of Dashboard Display</strong>
</p>
<p align="center">
    <img src="https://github.com/user-attachments/assets/e2594cca-9778-4c9b-ae33-0944ff6aabf2" alt="截屏2024-11-13 15 54 05" width="600">  
</p>

### 6.3.4 Other HTML Pages

- **Importance.html**
    - **Purpose**: This page presents fundamental ESG (Environmental, Social, and Governance) concepts, relevant metrics, and their importance in sustainability, all tailored to each user role (e.g., person, firm, regulator).

- **About.html**
    - **Purpose**: Provides a comprehensive introduction to the ESGjoy platform, explaining its mission, objectives, and long-term goals.

- **Help.html**
    - **Purpose**: A guidance page on understanding ESG metrics, scoring, and industry trend analysis.

### 6.3.5 Static and Template Files

- **Templates**: HTML files defining front-end structure, including main pages.
- **Static**: CSS, images and JavaScript files for styling and user interactivity.





