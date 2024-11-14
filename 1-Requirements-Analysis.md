# 1.1 Users
We categorize the primary users of ESG reports and summarized the needs of different users:

___General Users___: Interested in content related to their own interests or values, such as product quality and safety, carbon footprint, and environmental impact.

___Investors___: Require efficient and reliable ESG scoring data to evaluate a company's sustainability performance, supporting investment decisions.

___Management___: Aims to understand the company’s ESG scores to develop improvement strategies and showcase achievements to stakeholders.

# 1.2 Pain Points
Currently, obtaining ESG data presents the following challenges:
1. ESG scoring models lack transparency, and standards are inconsistent.

- ESG scoring models vary significantly in transparency. Different rating agencies like MSCI, S&P Global, and Dow Jones use distinct standards, often resulting in considerable differences in ESG scores for the same company across platforms. For instance, a company might receive a high MSCI rating but fall short in S&P Global's evaluation. This discrepancy arises because each agency has its own methodology for weighting ESG factors, choosing specific metrics and selecting data sources.

- Some agencies rely more on voluntarily disclosed company information, while others consider third-party data and news reports.Investors may misinterpret a company’s actual ESG performance when relying on these ratings. For example, Company A might receive an “AA” rating from MSCI but only a “BB” from S&P Global, making it challenging for investors to gauge the company's sustainability.

- The lack of standardized scoring models also complicates comparisons and oversight by regulatory bodies and stakeholders, leading to potential gaps in communication and trust.

2. Scoring data is generally not updated in real-time, making it difficult to access a company’s current status instantly.

- Most ESG scores are updated infrequently, typically on an annual basis rather than in real-time, meaning they may not reflect a company’s latest situation.

- A company might receive a high rating early in the year based on its previous annual ESG report, but an unforeseen mid-year incident, such as an environmental spill or labor dispute, could impact its ESG performance, which would not be captured until the next rating cycle.

- Since the ESG rating is not updated in real time, investors and stakeholders would still be basing decisions on outdated ratings throughout the year.
This gap could not only erode trust but also lead to inaccurate investment decisions, missing opportunities to mitigate risks early.

- As ESG data fails to keep pace with changes in a company’s circumstances, regulatory bodies face challenges in monitoring corporate sustainability efforts effectively.

# 1.3 User Goals

___General Users___: Gain insight into aspects of the target company that align with their interests or values, to inform personal decision-making.

___Investors___: Quickly access objective, comparable ESG scores to make better investment decisions.

___Management___: Analyze the company’s ESG performance to enhance its reputation with investors.

# 1.4 Functional Requirements
Based on user goals and pain points, we have outlines the essential features that the project must achieve:

___Data Input and Storage___: Support for inputting ESG report data in PDF format, with automated data cleaning and standardization.

___Scoring Calculation___: Automated scoring based on the model.

___Access Control___: Different access modes for various user roles.

___Results Display___: Show various types of visualizations on a dashboard and provide customized reports for different user roles.