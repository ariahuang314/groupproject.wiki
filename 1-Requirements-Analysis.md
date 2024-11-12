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
