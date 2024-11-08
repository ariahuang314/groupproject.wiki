# Hello，ESG!

The project focuses on automating ESG report processing, extracting structured data, and conducting scoring.

## 1. Project Overview
   - **1.1 Background**: Describe the background of the project.
   - **1.2 Target**: Outline the project's main objectives.

## 2. Requirements Analysis
   - **2.1 User Personas**
     - Define target users: Identify target user groups, such as investors, company management, and ESG analysts. User groups can be categorized based on job position, age, skill level, etc.
     - Summary of user needs:
       - **Investors**: Need efficient and reliable ESG score data to evaluate companies' sustainability performance.
       - **Management**: Want to understand their company’s ESG score to develop improvement strategies and showcase achievements to stakeholders.
       - **Analysts**: Require in-depth data analysis to ensure the scoring model's transparency and interpretability.

   - **2.2 Pain Points**
     - Identify current difficulties in obtaining and analyzing ESG scores through research or interviews. Examples:
       - **Data retrieval difficulty**: Current ESG scoring requires data from multiple sources, making the process complex and time-consuming.
       - **Lack of consistency**: Inconsistent scoring standards from various sources make it difficult for users to perform cross-comparisons.
       - **Lack of real-time updates**: Many scores are not updated in real-time, failing to reflect the current state of companies.
       - **Model opacity**: The scoring methods and models are overly complex, making it hard for users to understand the reasons and logic behind scores.

   - **2.3 User Goals**
     - List the goals users hope to achieve through the ESG scoring system:
       - **Investors**: Quickly obtain objective, comparable ESG scores for better investment decisions.
       - **Management**: Analyze company performance in ESG dimensions to improve reputation among investors.
       - **Analysts**: Access and interpret the data and models behind scores, ensuring accuracy and fairness in scoring.

   - **2.4 Functional Requirements**
     - Based on user goals and pain points, specify the core functionalities needed in the system. These can be divided into essential and auxiliary features:
       - **Data Input and Management**: Support input of data in various formats with automatic cleaning and standardization.
       - **Score Calculation**: Provide automated ESG scoring functionality, allowing users to select different scoring dimensions or models.
       - **Result Display**: Present scoring results in chart or report formats, supporting various visualization types (e.g., bar charts, line charts, radar charts).
       - **Data Export**: Enable users to export scoring results in formats like Excel or PDF for sharing and analysis.
       - **Historical Data Analysis**: Users can view and compare historical data trends.
       - **Access Control**: Set different access permissions for various user roles (investors, management, analysts).

   - **2.5 Non-functional Requirements**
     - **Performance**: The system should process and display scoring results within a short time to ensure a smooth user experience.
     - **Security**: Ensure data safety, including data privacy protection, encryption during transmission, user authentication, and access control.
     - **Scalability**: The system architecture should be scalable to accommodate future data or user volume growth.
     - **Usability**: The user interface should be simple and intuitive for users to quickly start using the system.
     - **Compatibility**: Support multi-device access (e.g., PC, mobile) and compatibility with various browsers.

   - **2.6 User Scenarios**
     - **User Stories**: Demonstrate how different users would use the system through specific scenarios. For example:
       - *As an investor, Li Ming wants to quickly find ESG scores for various companies to inform his investment decisions.*
       - *As an ESG analyst, Wang Ting regularly analyzes company performance across ESG dimensions and hopes the system provides detailed dimension scores with support for historical data analysis.*

   - **2.7 Prioritized Requirements**
     - Determine high-priority requirements based on user feedback and project resources.
       - **Key Requirements**: Prioritize core requirements such as score calculation, visualization, and data export.
       - **Secondary Requirements**: Include optional or value-added features, such as multidimensional score comparison and real-time data updates.

   - **2.8 User Experience Goals**
     - Set specific goals for user experience, such as interface friendliness, ease of operation, and response speed:
       - **Ease of Use**: Ensure users can complete a scoring query within three steps.
       - **Timely Data Feedback**: Control the time from query to result display within 1-2 seconds.

## 3. Technical Architecture
   - **3.1 System Architecture Overview**
     - **Architecture Diagram**: Present the overall architecture diagram of the project, including interactions between frontend, backend, database, and third-party services. Simple diagram tools like Draw.io or Lucidchart can be used.
     - **Architecture Type**: Explain the system architecture type, such as microservices, monolithic, service mesh, or event-driven architecture.
     - **Data Flow**: Describe data flow within the system, e.g., how user input data is transmitted to the backend and then returned to the frontend for display.

   - **3.2 Technology Stack**
     - **Frontend**: List frontend frameworks and technologies used (e.g., React, Vue.js, or Angular) and key UI component libraries or CSS frameworks (e.g., Material UI or Bootstrap).
     - **Backend**: List backend frameworks and languages (e.g., Node.js + Express, Django, Flask) and API design styles (RESTful or GraphQL).
     - **Database**: Specify the type and choice of database (e.g., PostgreSQL, MySQL, MongoDB) and briefly explain the reason for its selection.
     - **Data Storage and Caching**: If caching services (e.g., Redis) or data storage solutions (e.g., S3, Firestore) are used, list and briefly explain their purposes.
     - **Other Technologies and Tools**: Include automation tools, CI/CD tools (e.g., GitHub Actions, Jenkins), as well as logging systems (e.g., ELK Stack) and message queues (e.g., RabbitMQ, Kafka).

   - **3.3 Module Structure**
     - **Module Structure**: Explain the distribution of main project modules, such as frontend modules (e.g., data display, user management), backend modules (e.g., authentication, score calculation), and data processing modules.
     - **Module Function Description**: Briefly describe each module's function. For example, the data processing module is responsible for cleaning and preprocessing data, and the scoring module generates ESG scores based on rules or models.

   - **3.4 Data Flow and Processing Workflow**
     - **Data Collection and Cleaning**: Explain how data is collected and standardized from external or internal data sources.
     - **Scoring Calculation Process**: Describe the ESG scoring calculation process, including data input, feature extraction, and scoring model application.
     - **Data Storage and Retrieval**: Detail where and how data is stored and retrieved to enable fast data read/write operations.

   - **3.5 API Design**
     - **API Layers**: Describe the API's structural layers, such as user authentication, data queries, and score calculation.
     - **Endpoint Definition**: List main API endpoints and their functions, e.g., `/api/v1/score` for retrieving ESG scores.
     - **Data Format**: Specify the data format for API requests and responses (e.g., JSON), and provide examples for each endpoint's request and response.

   - **3.6 Security**
     - **Authentication and Authorization**: List the authentication mechanisms used (e.g., JWT, OAuth) and how different user access permissions are implemented.
     - **Data Encryption**: Describe encryption methods for data during transmission (e.g., HTTPS) and data storage encryption.
     - **API Security**: Briefly introduce how to secure API endpoints from attacks, e.g., rate limiting, input validation, and CSRF protection.

   - **3.7 Deployment and Infrastructure**
     - **Deployment Environment**: Describe the system deployment environment (e.g., AWS, GCP, Azure, or on-premises servers).
     - **CI/CD Workflow**: Outline the automated process from development to production, and list CI/CD tools used.
     - **Containerization and Orchestration**: If containerization (e.g., Docker) is used, describe the containerization strategy and orchestration tools (e.g., Kubernetes).
     - **Monitoring and Logging**: List system monitoring and logging tools (e.g., Prometheus, Grafana) and briefly describe monitoring metrics and logging.

   - **3.8 Scalability and Maintainability**
     - **Scalability Design**: Describe how the system scales to accommodate growth in users and data, e.g., horizontal scaling.
     - **Fault Tolerance and Backup**: Explain how the system handles errors and faults, and if backup and disaster recovery plans are in place.
     - **Code Maintainability**: List measures taken to improve code readability and maintainability, such as modular design, documentation, and coding standards.

## 4. Data Processing Pipeline
   - **4.1 Data Sources**
     - **Data Types**: Specify the types and dimensions of data used in the project, such as financial, environmental, social responsibility, and governance data.
     - **Data Sources**: List specific data sources, such as public datasets, third-party APIs, company internal data, or manually collected data.
     - **Data Update Frequency**: Describe the data update cycle (e.g., daily, monthly, or real-time) to ensure timely scores.

   - **4.2 Data Collection**
     - **Automated Data Collection**: Describe how data is collected through APIs, web scraping, or data imports.
     - **Manual Data Input**: Explain manual data collection or upload if needed.
     - **Data Collection Tools and Workflow**: List tools or platforms used for data collection (e.g., Python's requests library, BeautifulSoup, third-party APIs) and briefly describe the process.

   - **4.3 Data Cleaning and Preprocessing**
     - **Missing Value Handling**: Explain how to handle missing values (e.g., fill, delete, or mark as missing).
     - **Outlier Handling**: Describe how to identify and handle outliers to ensure they do not distort scoring results.
     - **Data Standardization and Normalization**: Describe how to convert data into a consistent format or range (e.g., currency unification, normalization to a 0-1 range).
     - **Data Format Conversion**: Explain standardizing date formats, string encoding, etc., to ensure data consistency during processing.

   - **4.4 Data Integration**
     - **Multi-source Data Merging**: Describe how data from multiple sources is combined into a unified structure.
     - **Deduplication and Matching**: Explain how to identify and remove duplicate records, ensuring data uniqueness.
     - **Alignment of Dimensions and Metrics**: Align dimensions from different data sources as required by the scoring model, e.g., matching financial and environmental data by company name and time.

   - **4.5 Feature Engineering**
     - **Feature Selection**: Describe the features chosen as inputs for scoring calculation, such as carbon emissions, employee diversity, and governance structure.
     - **Feature Transformation**: Explain if feature transformations (e.g., logarithmic transformation, square root) are needed to enhance feature expression.
     - **Derived Features**: List derived features generated from existing data, such as calculating revenue per unit carbon emission.

   - **4.6 Data Storage and Management**
     - **Data Storage Method**: Specify the type of database used (e.g., SQL, NoSQL, file storage) and briefly explain the reason for its choice.
     - **Layered Storage**: If the data processing flow is complex, consider layered storage for raw data, processed data, and score data for easier management and tracking.
     - **Data Version Control**: Explain how data versions are managed to support traceability and validation during model updates or data changes.

   - **4.7 Data Quality Control**
     - **Quality Check Process**: List processes to check data quality, ensuring data accuracy. For instance, conduct consistency checks and range validation after each data import.
     - **Monitoring and Alerts**: Describe how data quality is monitored, such as setting alerts for data anomalies.
     - **Data Audit**: Record changes at each data processing step for analyzing problem sources and tracking the processing flow.

   - **4.8 Data Loading and Scoring Calculation**
     - **Data Loading**: Describe how cleaned and processed data is loaded into the scoring model for calculation, including batch and real-time loading.
     - **Scoring Calculation Process**: Briefly describe the scoring model’s calculation workflow and the types of data required.
     - **Resource and Performance Optimization**: If the scoring calculation involves large data or complex computation, explain optimization methods (e.g., parallel computation, caching).

   - **4.9 Data Output and Visualization**
     - **Data Output Format**: Specify the format for outputting scoring results, such as JSON, CSV, or database storage, for subsequent use and display.
     - **Visualization**: Describe visualization methods for displaying scoring results, such as line charts, radar charts, or score heatmaps, to help users understand data.

   - **4.10 Data Privacy and Security**
     - **Privacy Protection**: Describe how to protect the privacy of user or company data, e.g., removing sensitive information or data anonymization.
     - **Data Security Measures**: Outline data security measures such as encryption and access control to prevent data breaches during processing.

## 5. Scoring Model
   - **5.1 Model Overview**
     - **Model Objective**: Briefly explain the model's design goal, such as measuring a company’s environmental, social, and governance (ESG) performance.
     - **Model Type**: Describe the type of scoring model, such as rule-based, machine learning, deep learning, or a combination.

   - **5.2 Scoring Dimensions**
     - **Dimension Breakdown**: List the dimensions included in the scoring, such as Environment (E), Social (S), and Governance (G).
     - **Sub-metrics**: Further break down each dimension into sub-metrics, e.g.:
       - **Environment**: Carbon emissions, energy use, waste management, water conservation.
       - **Social**: Employee diversity, community relations, employee welfare, health and safety.
       - **Governance**: Board structure, shareholder rights, corporate transparency.
     - **Weighting for Each Dimension**: Describe the weight assigned to each dimension or sub-metric in the total score and the method for determining weights.

   - **5.3 Scoring Methodology**
     - **Rule-based Scoring**: If using a rule-based scoring model, list how rules are created. For example, set score ranges for an environmental metric and categorize scores as "low," "medium," or "high."
     - **Machine Learning Model**: If using machine learning, detail the reason for model selection (e.g., regression, classification, decision tree, random forest, neural networks).
     - **Hybrid Scoring Model**: If combining rule-based and machine learning models, explain how each part collaborates. For instance, the rule model may filter data, and the machine learning model handles final scoring.

   - **5.4 Model Training and Data**
     - **Training Dataset**: List data sources and datasets used for model training, ensuring they cover diverse company types and scoring scenarios.
     - **Data Preparation**: Briefly describe how training data is processed, including feature selection, missing value handling, and data standardization.
     - **Dataset Split**: Explain the dataset split (e.g., 80:10:10 for training, validation, and test sets) to ensure model accuracy.
     - **Data Labels**: Describe how labels are defined and sourced if the model requires supervised learning.

   - **5.5 Model Algorithm and Workflow**
     - **Algorithm Workflow**: Briefly describe the core algorithm workflow, e.g., data input, feature extraction, and score calculation.
     - **Weight Allocation**: If scoring involves weight allocation, list the weight distribution of each metric and the method of calculation.
     - **Calculation Process**: List steps in the scoring model calculation to understand how scores are generated. For instance, explain if the ESG score is a weighted average of each dimension.

   - **5.6 Model Evaluation and Validation**
     - **Evaluation Metrics**: List metrics used to evaluate model effectiveness, such as accuracy, mean squared error (MSE), AUC.
     - **Cross-validation**: Describe the cross-validation or other validation strategies applied to the model.
     - **Model Interpretability**: Describe how to ensure model interpretability (e.g., using SHAP values, LIME) to help users understand the basis of scores.
     - **Model Limitations**: State any model limitations, such as reliance on specific data sources or lack of real-time updates.

   - **5.7 Visualization of Scoring Results**
     - **Visualization Types**: List the types of visualizations used for scoring results, such as charts, radar charts, bar graphs, to help users interpret results.
     - **Dimension Display**: Describe how scores for different dimensions are presented visually, with an explanation of how graphs illustrate company ESG performance.

   - **5.8 Scoring Output**
     - **Output Format**: Describe the output format for scores (e.g., JSON, CSV) to enable integration with other systems.
     - **Scoring Levels**: Specify score categories, e.g., A, B, C, or range categories such as high, medium, low to help users interpret results.
     - **Detailed Explanation**: Provide explanations for scores to help users understand the meaning behind each score.

   - **5.9 Model Improvement and Optimization**
     - **Optimization Plan**: Describe planned model optimizations, such as adding new metrics, adjusting weights, or switching algorithms.
     - **Feedback and Adjustment**: Explain how user feedback will drive continuous model adjustments, such as parameter tuning or incorporating new data sources.

   - **5.10 Fairness and Compliance**
     - **Fairness**: Describe how the model ensures fairness and avoids biases towards certain types of companies or industries.
     - **Compliance**: Explain how the scoring model adheres to industry or regional ESG scoring standards to ensure regulatory compliance.

## 6. Frontend Design
   - **6.1 User Interface Overview**: Describe the overall design philosophy, including main layout and design principles.
   - **6.2 Core Page Design**: Detail each core page design, such as the data input page and scoring result display page.
   - **6.3 User Interaction Flow**: Explain how users interact with the frontend, listing typical user flows.
   - **6.4 Visualization Tools**: List visualization tools and chart types used to present scoring results, facilitating data comprehension.
   - **6.5 Responsive Design and Compatibility**: Describe how the frontend design adapts to various devices (PC, mobile) and handles browser compatibility.

## 7. API Design
   - **7.1 API Structure Overview**: Introduce the API structure and design style (e.g., RESTful, GraphQL).
   - **7.2 Endpoint Definition**: List key API endpoints and their functionality.
   - **7.3 Request and Response Formats**: Describe the API's request and response formats (e.g., JSON) with examples.
   - **7.4 Data Interaction Protocol**: Explain the data interaction protocol (e.g., HTTP, WebSocket) and security measures.
   - **7.5 API Version Control**: Describe version management strategies for API updates.
   - **7.6 API Rate Limiting and Security**: Describe methods for preventing abuse (e.g., rate limiting) and securing the API.

## 8. Testing & Deployment
   - **8.1 Testing Strategy Overview**: Summarize testing strategies, including unit, integration, and system testing.
   - **8.2 Unit Testing**: Outline testing methods for individual modules to ensure core functionality.
   - **8.3 Integration Testing**: Describe methods for testing interactions between different modules.
   - **8.4 Performance Testing**: Explain methods for testing system performance under heavy load.
   - **8.5 Automated Testing Tools**: List tools used for testing (e.g., Selenium, Jest) and their roles.
   - **8.6 Deployment Environment**: Describe the system deployment environment and hosting platform.
   - **8.7 CI/CD Workflow**: Outline the automated deployment pipeline and tools used (e.g., Jenkins, GitHub Actions).
   - **8.8 Post-deployment Monitoring**: Introduce monitoring tools and key metrics for tracking system performance.

## 9. Project Management
   - **9.1 Project Progress Tracking**: Display project stages, milestones achieved, and pending tasks.
   - **9.2 Task Allocation**: Detail task assignments and roles for team members.
   - **9.3 Communication Tools**: Describe the tools (e.g., Slack, Trello) and processes used for team communication.
   - **9.4 Documentation Management**: Explain how project documentation is organized and managed (e.g., on GitHub).
   - **9.5 Risk Management**: List potential project risks and mitigation strategies.

## 10. FAQ & Troubleshooting
   - **10.1 Common Questions**: List common questions users may have and their answers.
   - **10.2 Troubleshooting Guide**: Provide steps to help users and developers diagnose issues quickly.
   - **10.3 Error Code Explanation**: List common error codes and their meanings to aid in problem resolution.
   - **10.4 Support Channels**: Describe contact methods for support (e.g., GitHub Issues or support email).

## 11. Future Development
   - **11.1 Planned Feature Enhancements**: List possible future enhancements, such as adding more ESG dimensions and improving scoring algorithms.
   - **11.2 Scalability Improvements**: Describe plans to enhance system scalability for more users and data.
   - **11.3 New Technology Applications**: List potential new technologies to consider, such as AI prediction models and automated data cleaning tools.
   - **11.4 User Feedback Plan**: Explain how user feedback will be gathered to guide continuous improvement.
   - **11.5 Long-term Maintenance and Updates**: Describe the long-term maintenance plan and update cycle for the system.
