# Overview

The **ESGjoy System** is a web-based ESG (Environmental, Social, and Governance) analytics platform built using **HTML**, **Flask**, **MySQL**, and **Dash**. The system allows users to upload, view, and analyze ESG reports with a user-friendly interface. 

With different functionalities for distinct roles—**person**, **firm**, and **regulator**—the platform facilitates ESG data management and analysis through **registration**, **login**, **profile management**, and **interactive dashboards**.

# Technologies Used

- **HTML**: For front-end structure, page design, and user interface elements.
- **Flask**: As the back-end web framework for handling requests, managing routes, and linking the front end with the back-end logic.
- **MySQL**: For data storage and management, storing user data, ESG reports, and role-specific information.
- **Dash**: For data visualization, providing interactive dashboards with ESG insights.

# Project Structure

### Main Application (main.py)
   - **Purpose**: The core application file, receiving front-end input and upload information, connecting NLP model, initializing the Flask app, setting up routing, and connecting the front end with MySQL.
   - **Key Functions**:
     - **User Registration**: Enables user sign-up with role specification (person, firm, regulator).
     - **Login/Logout**: Manages session-based authentication.
     - **Password Modification**: Allows users to securely update passwords.
     - **Role-Based Access Control**: Defines permissions for each role, controlling content and accessible functionalities.
     - **Unified control whole system**: Launches nlp model, ESG score prediction, drawing dashboard and other functions.
