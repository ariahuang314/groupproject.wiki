# 5.1 Model Description

## Model Objectives
Assess and quantify a company's performance in terms of ___environmental___, ___social responsibility___, and ___governance___ (ESG) factors. These scores assist investors, companies, and stakeholders in understanding a company’s sustainability and social responsibility risks. This, in turn, supports sustainable business practices, helping governments, businesses, and investors identify and manage non-financial risks, thereby promoting sustainable development.

## Model Type
___A rule-based scoring model___ is used: specific scoring rules, weights, and thresholds are set to extract structured data and convert it into a composite score and rating to evaluate the ESG performance of a particular company.

# 5.2 Scoring Methodology

We mainly base our scoring steps on the following three points:

## Indicator score calculation
The score for each dimension is based on two types of indicators: ___disclosure indicators___ and ___rating indicators___. The scores for both disclosure and rating indicators range from 0 to 100. The Environmental (E), Social (S), and Governance (G) dimensions each receive their respective scores.

## Weighted total score
The score for each indicator is weighted according to its importance in the overall ESG performance, resulting in a company's weighted total score.

## ESG letter rating
The company's final ESG performance is converted into a letter rating, ranging from the highest ___AAA___ to the lowest ___CCC___. This rating is determined through a predefined score-to-letter rating matrix.

<div align="center"> 
  <img src="https://github.com/user-attachments/assets/d430d13e-f97e-4dfd-b11f-7e2c6f6aa29b" alt="Hierarchy of ESG Scores" width="400">
</div>
<div align="center">
  Table 1: Hierarchy of ESG Scores
</div>

# 5.3 Scoring Dimensions

## 5.3.1 Indicator Framework
We refer to the ___SGX ESG indicator framework___ and incorporate the unique characteristics of the ___MSCI___ healthcare industry, ultimately identifying ___18 key issues___ and ___39 indicators___, resulting in the following hierarchical structure:


<div align="center">
  <img width="500" alt="ESG Ratings Key Issue hierarchy" src="https://github.com/user-attachments/assets/29793bf1-c2e2-4b0d-9d4b-0ac5023dbbe8">
</div>
<div align="center">
  Table 2: ESG Ratings Key Issue hierarchy
</div>

## 5.3.2 Rating & scores

Further break down each dimension into sub-metrics, e.g.:

### 5.3.2.1 Overall Company ESG Rating
The top-level assessment is the overall Company ESG Rating, based on a global seven-band scale ranging from AAA (the highest ESG Rating) to CCC (the lowest ESG Rating). This rating system, referencing ___MSCI’s standards___, is not absolute but is intended to be interpreted relative to performance within the healthcare industry. The purpose of this rating is to interpret the company’s ESG performance in comparison with industry peers.

<div align="center">
  <img width="700" alt="The final Industry-Adjusted Company Score mapped to a letter rating" src="https://github.com/user-attachments/assets/233c3897-cc28-4da4-9322-e59385d3def6">
</div>
<div align="center">
  Table 3: The final Industry-Adjusted Company Score mapped to a letter rating
</div>

### 5.3.2.2 Overall Company ESG Scoring
The overall ESG score of a company is calculated as a weighted average of scores across key ESG issues. Each critical issue is assigned a specific weight based on its importance, and the final score reflects the aggregated performance across all weighted indicators.

### 5.3.2.3 Key Metrics scores
The ESG scoring framework assigns scores based on three main indicator types: Disclosure, Rating, and Special Indicators. Each company receives a score on selected key indicators, with values ranging from 0 to 100. The specific scoring criteria are provided in the table below. 

<div align="center">
<img width="500" alt="Metrics scoring criteria" src="https://github.com/user-attachments/assets/6c9e063c-3839-4f6a-96d5-51850d6b0086">
</div>
<div align="center">
  Table 4: Metrics scoring criteria
</div>

### 5.3.3 Weighting for Each Dimension

___What Topics Are Important?___

Due to the nature of their primary business, the ESG focus varies across industries. For instance, in the financial industry, governance-related topics (such as corporate governance, transparency, and compliance) are more frequently emphasized. In the consumer goods industry, topics related to supply chain management and social responsibility appear more often. In the healthcare industry, topics such as medical waste management and social welfare are more prevalent. Therefore, we aim to reflect the importance of these topics in the scoring by assigning appropriate weights.

___Method for Creating the Dictionary___

1) Collect a set of documents related to specific topics and use natural language processing techniques to extract the most representative terms from the text.
2) Review industry reports, research papers, and ESG reports that cover specific topics, and extract frequently occurring keywords.
3) Use synonym and thesaurus tools to expand the range of keywords and capture more content related to the topics.

___Calculation of Weights___

We collected 83 ESG reports from publicly listed companies across various sub-sectors within Singapore’s healthcare industry. By calculating the frequency of topic mentions, we established weights for each metric.

<div align="center">
<img src="https://github.com/user-attachments/assets/2edb22da-70e7-4cbf-8892-b82e0640f169" alt="Frequency Distribution" width="750">
</div>
<div align="center">
Table 5: Distribution of ESG reports in the healthcare industry
</div>
More detail about the calculation of Weights will be find in `Scoring system/scoring code.ipynb`.

# 5.4 Scoring Output
## Data Output Format
The output should be in CSV format, importable into database systems to facilitate batch data processing and ensure seamless integration of the scoring model with other systems.

# 5.5 Visualization of Scoring Results
We creat a visualization dashboard accessible to various roles, displaying the ESG report scores and summarizing key insights for users.

[More details about the Design of the Visualization Dashboard](https://github.com/ariahuang314/groupproject/wiki/6-Frontend-Design)


# 5.6 Model Improvement and Optimization
The advantages of a rule-based scoring model lie in its transparency, simplicity, and ease of interpretation, allowing users to clearly understand the basis and process of scoring. However, this model has limitations due to the subjectivity of its rules and limited adaptability to complex situations. For example, simple threshold settings may overlook dynamic factors and differences across industries. Therefore, the rules need to be regularly updated to ensure the model's accuracy and relevance.

