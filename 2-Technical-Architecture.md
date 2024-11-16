
**Frontend Main Features:**  
1. **User Interface Design**: Provides an intuitive and user-friendly interface, including login pages, dashboards, and analysis result displays.  
2. **Data Visualization**: Displays visual comparisons of a company's performance in Environmental (E), Social (S), and Governance (G) dimensions against industry averages using bar charts and other visual aids.  
3. **Interactive Analysis**: Allows users to select specific ESG metrics of interest, dynamically adjusting the dashboard to display relevant data.  
4. **File Upload**: Enables users to upload annual sustainability reports for backend data processing.  

**Backend Main Features:**  
1. **Data Processing and Analysis**: Integrates multiple modules to extract, clean, and structure text from PDF documents.  
2. **Metric Classification and Scoring**: Utilizes advanced models (e.g., BERT) to calculate scores for qualitative and quantitative metrics and generate an overall ESG score.  
3. **LLM Model Support**: Incorporates OpenAI-based language models to extract ESG-related metrics from semi-structured text, including key indicators, values, units and confidence scores, providing robust semantic understanding for data analysis.  
4. **Scoring Calculation**: Utilizes a specialized scoring method to combine the extracted ESG metrics with predefined scoring rules, generating scores for Environment (E), Social (S) and Governance (G). This module ensures the accuracy and consistency of the scoring logic, providing users with reliable reference results.
5. **Result Storage**: Stores the processed ESG data and its analysis results in a structured database, enabling efficient data management and supporting fast querying and further analysis. The database link prioritizes efficiency and security, ensuring that users can access relevant data anytime.

**Conclusion**: 
The frontend focuses on user experience and data visualization, while the backend handles core data processing and functionality. Together, the architecture enables the seamless visualization and analysis of ESG reports. [See more details in the code section.](https://github.com/ariahuang314/groupproject) 

后面的这一大段是AI生成的吗？前面这段我大概把前后端干了什么总结了一下，如果不OK我可以再改
---------------------------------------------------------------------------------------------------

**3.1 System Architecture Overview**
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
