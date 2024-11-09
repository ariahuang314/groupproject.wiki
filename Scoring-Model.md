# 5.1 Model Description
 - **Model Objectives**: To assess and quantify a company's performance in terms of environmental, social responsibility, and governance (ESG) factors. These scores assist investors, companies, and stakeholders in understanding a company’s sustainability and social responsibility risks. This, in turn, supports sustainable business practices, helping governments, businesses, and investors identify and manage non-financial risks, thereby promoting sustainable development.
- **Model Type**: A rule-based scoring model is used: specific scoring rules, weights, and thresholds are set to extract structured data and convert it into a composite score and rating to evaluate the ESG performance of a particular company.

# 5.2 Scoring Methodology**
 - **Rule-based Scoring**: If using a rule-based scoring model, list how rules are created. For example, set score ranges for an environmental metric and categorize scores as "low," "medium," or "high."
 - **Machine Learning Model**: If using machine learning, detail the reason for model selection (e.g., regression, classification, decision tree, random forest, neural networks).
 - **Hybrid Scoring Model**: If combining rule-based and machine learning models, explain how each part collaborates. For instance, the rule model may filter data, and the machine learning model handles final scoring.

# 5.3 Scoring Dimensions**
 - **5.3.1 Indicator Framework**: List the dimensions included in the scoring, such as Environment (E), Social (S), and Governance (G).
 - **5.3.2 Rating & scores**: Further break down each dimension into sub-metrics, e.g.:
   - **Environment**: Carbon emissions, energy use, waste management, water conservation.
   - **Social**: Employee diversity, community relations, employee welfare, health and safety.
   - **Governance**: Board structure, shareholder rights, corporate transparency.
 - **5.3.3 Weighting for Each Dimension**: 
   - **What Topics Are Important?**: Due to the nature of their primary business, the ESG focus varies across industries. For instance, in the financial industry, governance-related topics (such as corporate governance, transparency, and compliance) are more frequently emphasized. In the consumer goods industry, topics related to supply chain management and social responsibility appear more often. In the healthcare industry, topics such as medical waste management and social welfare are more prevalent. Therefore, we aim to reflect the importance of these topics in the scoring by assigning appropriate weights.
   - **Method for Creating the Dictionary**: 
     1) Collect a set of documents related to specific topics and use natural language processing techniques to extract the most representative terms from the text.
     2) Review industry reports, research papers, and ESG reports that cover specific topics, and extract frequently occurring keywords.
     3) Use synonym and thesaurus tools to expand the range of keywords and capture more content related to the topics.
   - **Calculation of Weights**: We collected 83 ESG reports from publicly listed companies across various sub-sectors within Singapore’s healthcare industry. By calculating the frequency of topic mentions, we established weights for each metric.
![Frequency Distribution](https://github.com/user-attachments/assets/2edb22da-70e7-4cbf-8892-b82e0640f169)

# 5.4 Scoring Output**
 - **Data Output Format**: The output should be in CSV format, importable into database systems to facilitate batch data processing and ensure seamless integration of the scoring model with other systems.

# 5.5 Visualization of Scoring Results**
 - TBC

# 5.6 Model Improvement and Optimization**
 - The advantages of a rule-based scoring model lie in its transparency, simplicity, and ease of interpretation, allowing users to clearly understand the basis and process of scoring. However, this model has limitations due to the subjectivity of its rules and limited adaptability to complex situations. For example, simple threshold settings may overlook dynamic factors and differences across industries. Therefore, the rules need to be regularly updated to ensure the model's accuracy and relevance.

