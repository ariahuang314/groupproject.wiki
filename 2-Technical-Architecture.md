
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