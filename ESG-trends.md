# ESG Analysis Report for the Healthcare Sector (2020-2022)


## Introduction

This report provides a comprehensive analysis of Environmental, Social, and Governance (ESG) performance in the healthcare sector from 2020 to 2022. Using the ESG-Bert model, the report examined sector-wide ESG scores and identified key trends and patterns in specific ESG dimensions. Additionally, the report analyzed the financial data of Johnson & Johnson, Boston Scientific Corporation, and UnitedHealth Group Inc. to explore the correlation between ESG scores and financial performance.


## Methodology

### 1.	Data Collection
ESG Reports: Collected URLs for ESG reports from 2020 to 2022 for the healthcare sector from [ResponsibilityReports](https://www.responsibilityreports.com/).
Financial Data: Financial data for Johnson & Johnson, Boston Scientific Corporation, and UnitedHealth Group Inc. was sourced from [Companies Market Cap](https://companiesmarketcap.com/), focusing on key financial indicators relevant to our analysis.

### 2.	ESG Analysis Using ESG-Bert
The ESG-Bert model (https://github.com/quantmuse/esg-bert) was applied to each report, producing scores across multiple ESG dimensions, including waste management, greenhouse gas emissions, supply chain management, business ethics, systemic risk management, and data security.

### 3.	Data Analysis
Leveraged Pandas, Statsmodels, Matplotlib, and NumPy to analyze data and derive meaningful insights.


## Analysis and Findings

### 1.	ESG Trends in the Healthcare Sector

#### Sector ESG Score Analysis
 

The Environmental (E) and Governance (G) scores for the healthcare sector show a generally stable or upward trend from 2020 to 2022, indicating ongoing improvement in these areas. In contrast, the Social (S) score remains low and fluctuates slightly, suggesting ongoing challenges in social responsibility initiatives.

#### Labels Trends Analysis
 

From 2020 to 2022, the healthcare sector has shown improvements in Waste and GHG Emissions management and Supply Chain Management, indicating stronger environmental practices and supply chain efficiency. However, areas like Systemic Risk and Data Security have declined, highlighting potential weaknesses in managing risks and securing data effectively.

#### Sub-industry Trends Analysis
 
Drug Manufacturers show improving environmental scores, steady governance, but face declining social scores, highlighting challenges in social responsibility.

Medical Appliances & Equipment maintain consistent governance, slight environmental improvement, and similar social score declines, pointing to sector-wide social responsibility issues.
 
Health Care Plans make notable environmental progress with slight social and governance improvements, reflecting a strong focus on environmental responsibility but a slower pace in other areas.

The healthcare sector is making notable progress in environmental practices, with gradual improvements in waste management and emissions across sub-sectors. Governance practices remain strong, though there are slight signs of decline in some areas. However, social responsibility remains an area of concern, with declining scores indicating challenges in maintaining social standards. This summary highlights that while the sector is strengthening its environmental and governance practices, more consistent efforts are needed to improve social responsibility across healthcare sub-sectors.

### 2.	Strengths and Weaknesses in ESG Practices

#### Score Ranking
 
The healthcare sector excels in environmental management, including water and hazardous materials practices, and demonstrates a strong commitment to employee engagement and diversity. However, weaknesses in customer welfare, privacy, and business model resilience highlight areas where the sector could improve to enhance overall ESG performance.

#### ESG Score Comparison (Sector VS Industry)
 
- Environmental Score (E) Comparison: The healthcare sector average environmental score is relatively high, with Drug Manufacturers scoring the highest (5.66) and Health Care Plans scoring the lowest (5.09). This indicates that while environmental practices are strong across the sector, there is room for improvement, especially in Health Care Plans.

- Social Score (S) Comparison: Social scores are generally low across all healthcare sub-sectors, with Health Care Plans scoring the highest (3.96) but still below the sector average. This suggests that social responsibility is a consistent challenge within the sector, highlighting the need for enhanced efforts in areas like customer welfare and community engagement.

- Governance Score (G) Comparison: Governance scores are stable and strong across all industries, with Medical Appliances & Equipment scoring the highest (5.89), reflecting a well-established commitment to governance practices within the healthcare sector. This stability in governance practices is a strength that contributes positively to the sector's overall ESG profile.

#### ESG Labels’ Score Comparison (Sector VS Industry) 
 

- Strengths in Drug Manufacturers: Drug Manufacturers exceed the healthcare sector average in categories like Water and Wastewater Management, Employee Health and Safety, and Waste and Hazardous Materials Management, showing a strong focus on environmental sustainability and employee safety within this sub-sector.

- Areas for Improvement: Drug Manufacturers score below the sector average in Customer Privacy, Competitive Behavior, and Systemic Risk Management, indicating potential weaknesses in data protection, ethical competition, and long-term risk preparedness compared to the broader healthcare sector.


- Strengths in Medical Appliances & Equipment: This sub-sector surpasses the healthcare sector average in Waste and Hazardous Materials Management, Water and Wastewater Management, and Employee Health and Safety, indicating a strong commitment to environmental stewardship and worker protection.

- Areas for Improvement: Medical Appliances & Equipment falls below the sector average in Air Quality, Customer Privacy, and Competitive Behavior, suggesting areas where the sub-sector could enhance performance in environmental impact, data protection, and ethical competitive practices.

 

- Strengths in Health Care Plans: Health Care Plans exceed the sector average in Waste and Hazardous Materials Management, Employee Health and Safety, and Water and Wastewater Management, indicating strong environmental practices and a focus on employee safety.

- Areas for Improvement: Health Care Plans fall below the sector average in Customer Privacy, Competitive Behavior, and Systemic Risk Management, suggesting the need for improvement in data protection, ethical competition, and long-term risk mitigation strategies.

#### Strengths

- The healthcare sector excels in environmental management across all sub-sectors, with high scores in Waste and Hazardous Materials Management and Water and Wastewater Management, reflecting a strong commitment to sustainability.

- Employee Health and Safety is a consistent strength, indicating a focus on providing safe working conditions and promoting workforce well-being.

- Governance practices are robust, with high scores across the board, showcasing strong adherence to ethical standards and regulatory compliance.

#### Weaknesses

- Social Responsibility is an area for improvement, especially in Customer Privacy and Customer Welfare, where lower scores suggest that patient data protection and well-being are not fully optimized.

- Competitive Behavior scores indicate a need for enhanced ethical practices in competition, which is below the sector average in multiple sub-sectors.

- Systemic Risk Management scores are lower, implying that healthcare companies may need to strengthen their strategies to address long-term and industry-wide risks more effectively.


### Correlation Between ESG Scores and Financial Performance

#### ESG VS Company Earning
 
Johnson & Johnson:
There is a strong positive correlation (0.97) between ESG scores and annual earnings. As the ESG score declines, annual earnings also decrease, indicating a close alignment between ESG performance and financial stability.

Boston Scientific Corporation:
A negative correlation (-0.71) is observed between ESG scores and annual earnings. As the ESG score rises in 2021, earnings decline, and when the ESG score drops in 2022, earnings increase. This suggests an inverse relationship, where ESG improvements may not directly translate into financial gains for Boston Scientific.

UnitedHealth Group Inc.:
A moderate positive correlation (0.71) exists between ESG scores and annual earnings. Although the ESG score peaks in 2021 and declines in 2022, earnings continue to rise steadily, suggesting that while ESG performance is beneficial, other factors may also drive financial growth.


#### ESG VS Company Market Cap

Johnson & Johnson: There is a strong positive correlation (0.96) between ESG scores and market cap. Despite declining ESG scores, the market cap has increased, suggesting that other financial or market factors may be driving its market value.

Boston Scientific Corporation: There is an inverse relationship, where a negative correlation is observed between ESG scores and market cap. As ESG scores rise, the market cap initially lags but then increases significantly, suggesting that higher ESG scores may not immediately impact market valuation.

UnitedHealth Group Inc.: The company shows a moderate positive correlation (0.57) between ESG scores and market cap. Market cap growth continues even as ESG scores fluctuate, implying that while ESG performance may support market value, it is likely not the primary driver.

#### ESG VS Company Expenses

Johnson & Johnson: There is a strong positive correlation (0.96) between ESG scores and annual expenses. As the ESG score declines, annual expenses also decrease, suggesting that reductions in ESG performance may coincide with cost-saving measures.

Boston Scientific Corporation: A negative correlation (-0.31) is observed between ESG scores and annual expenses. As the ESG score rises in 2021 and falls in 2022, expenses increase steadily, indicating that increased ESG performance may not directly lead to lower costs.

UnitedHealth Group Inc.: There is a moderate positive correlation (0.57) between ESG scores and annual expenses. While ESG scores fluctuate, expenses rise, implying that expenses may be increasing due to operational needs rather than directly reflecting ESG performance.


#### Summary

This part of analysis reveals varying degrees of correlation between ESG scores and financial performance across Johnson & Johnson, Boston Scientific Corporation, and UnitedHealth Group Inc.:

- Johnson & Johnson demonstrates a strong positive correlation between ESG scores and both market cap and annual earnings, while also showing alignment with lower expenses as ESG scores decrease. This suggests that robust ESG practices may support financial stability and investor confidence. The alignment between ESG scores and reduced expenses could indicate that cost-saving measures are part of Johnson & Johnson’s ESG strategy, potentially through sustainable operations or efficiency improvements.

- Boston Scientific Corporation shows a negative correlation between ESG scores and both market cap and annual expenses. As ESG scores improve, market cap initially lags but then increases, suggesting that the impact of ESG on valuation may be delayed or secondary to other financial factors. The steady rise in expenses despite fluctuating ESG scores may indicate that ESG initiatives in this company involve upfront investments or are less directly linked to cost reductions.

- UnitedHealth Group Inc. has a moderate positive correlation between ESG scores and both market cap and earnings, along with rising expenses. This indicates that while strong ESG performance supports market valuation and revenue growth, other factors—such as expanding operations and higher operational costs—may also drive expenses independently of ESG initiatives.

Potential Reasons for These Results

- Sector-Specific Factors: The healthcare industry’s reliance on research, development, and regulatory compliance may impact the direct correlation between ESG scores and financial metrics. For example, ESG-related expenses could reflect investments in compliance, safety, or patient care rather than immediate cost savings.

- Delayed Financial Impact: ESG initiatives often require long-term investment, and their financial benefits may take time to manifest. This is evident in Boston Scientific’s case, where expenses rise with ESG improvements, likely due to upfront costs.

- Investor Sentiment and Market Perception: High ESG scores can enhance investor confidence, as seen with Johnson & Johnson, where strong governance and sustainability practices positively influence market cap and earnings. However, for companies like Boston Scientific, market cap increases may lag ESG improvements, possibly due to investors waiting to see sustained ESG performance.

### Company ESG Analysis(Amgen Inc.)
 
#### Reason for increasing GHG_Emissions Score

- Carbon Neutrality and Scope 1 & 2 Emissions: Amgen invested in energy efficiency projects and low-carbon technologies, such as replacing large boilers with smaller, more energy-efficient ones at its Thousand Oaks facility, which reduced annual carbon emissions by approximately 465 metric tons. They expanded their electric vehicle fleet with a target of 1,800 EVs by 2027 and aimed for all Amgen facilities to achieve 100% renewable electricity by 2027.

- Supplier Engagement and Scope 3 Emissions: To address Scope 3 emissions, Amgen joined the Science Based Targets initiative (SBTi) and engaged suppliers in carbon reduction initiatives. They established a target to engage 73% of suppliers by spending in supporting science-based targets by 2027. This collaborative effort included training and resources to encourage emissions reductions across Amgen's supply chain, contributing to a comprehensive approach to emissions reduction.

 
#### Reason for increasing Product_Quality_And_Safety Score

- Enhanced Quality Management System (QMS): Amgen implemented a robust QMS that aligns with international standards (e.g., cGMP, ISO 13485, ICH), ensuring high product quality through extensive checks and regulatory compliance.

- Digital Strategy and Innovation: A new Digital Strategy and Innovation function within the Global Quality organization leverages data science and predictive analytics to proactively identify risks and prevent product defects.

- Integrated Product Surveillance (IPS) Program: The IPS program, launched in 2022, improved patient safety by enhancing process automation, record accuracy, and cross-functional oversight, enabling faster and more efficient issue resolution.

- Supplier Oversight and Training: Amgen introduced a global vendor training portal in 2022 and updated oversight processes to ensure supplier compliance with quality standards.

- Commitment to Continuous Improvement: Regular audits, corrective actions, and employee training on quality standards have further strengthened Amgen's focus on maintaining high levels of compliance and product safety.

 
Reason for decreasing Systemic_Risk_Management Score

- Limited Updates in Governance Practices: While the board structure and principles emphasize strong corporate governance, there may have been limited visible advancements or updates in the risk management framework over recent years, potentially impacting perception or scoring.

- Focus on Diversity over Risk Management: The governance narrative heavily focuses on board diversity and composition, with less emphasis on proactive, evolving risk management strategies. While diversity is essential, it may have diverted attention from continuous improvement in risk oversight.

- Lack of New Risk Mitigation Strategies: The materials highlight existing risk management practices but may lack new or enhanced strategies addressing emerging risks, such as cybersecurity or environmental risks. In the current dynamic risk landscape, stakeholders often expect frequent updates and proactive approaches to risk management.

- Perceived Gaps in Enterprise-Wide Risk Coverage: Although Amgen mentions an enterprise-wide approach to risk management, there might be perceived gaps in how comprehensively risks are addressed or communicated to stakeholders, leading to a lower score if these practices do not meet rising industry standards.


###  **Risk assessment**

- The analysis indicates significant insights into the relationship between ESG scores and financial risk metrics. At a 95% confidence level, the Value at Risk (VaR) is approximately -0.62, which suggests a potential 62% loss in market capitalization under adverse conditions. This highlights the substantial volatility in the sector, where external shocks or negative market events can have a considerable impact.

- While high ESG scores may not directly mitigate short-term volatility, they appear to contribute to improved long-term risk management. The ESG-related practices likely foster enhanced stakeholder trust and better risk governance, which could reduce the impact of market fluctuations over time. This is further evidenced by the adjustment of the company’s beta value, which decreased from 1.2 to 1.02 when factoring in the ESG score. The new beta suggests that companies with higher ESG scores demonstrate a slightly lower sensitivity to market changes, reflecting the potential for greater stability and resilience in the face of market volatility.

- In conclusion, while ESG scores may not entirely shield companies from short-term financial turbulence, they appear to offer significant risk mitigation over the long run by improving overall risk management and investor confidence. Companies should consider these benefits when evaluating their ESG strategies and integrate these factors into broader risk management frameworks.




### **Model Performance Evaluation**

- The Random Forest model demonstrated strong performance in predicting Governance scores. The R² value of 0.500 indicates that the model explains 50% of the variance in Governance scores, reflecting solid predictive accuracy.

- XGBoost showed robust performance, with an R² of 0.435, explaining 43.5% of the variance in Governance scores. While slightly lower than the Random Forest model, this is still a strong result, suggesting that XGBoost effectively fits the data.

- The Voting Regressor model achieved the best performance in predicting the overall ESG score, with an R² of 0.521, indicating that it explains more than 52% of the variance in ESG scores. This is the highest predictive accuracy among the models tested, suggesting that the Voting Regressor is highly effective in capturing the complexity of ESG factors.

- In conclusion,the Voting Regressor model demonstrated the strongest overall performance in predicting ESG scores, with an R² of 0.521, indicating high predictive accuracy.The Random Forest model showed strong results in predicting Governance scores (R² = 0.500), while XGBoost also performed well (R² = 0.435), reflecting effective model fitting for Governance predictions.



## Conclusion

This project provided a comprehensive analysis of ESG trends, strengths, and weaknesses, and the relationship between ESG scores and financial performance within the healthcare sector, focusing on Johnson & Johnson, Boston Scientific Corporation, and UnitedHealth Group Inc. Using the ESG-Bert model to evaluate ESG scores across various dimensions alongside collected financial data, the study revealed how environmental, social, and governance practices are reflected in financial outcomes. While the healthcare sector demonstrated strengths in waste management and employee safety, challenges persisted in areas like customer privacy and competitive ethics. Each company's distinctive ESG approach also highlighted how diverse strategies can influence financial metrics, such as market cap, earnings, and expenses, in different ways.

This project underscores that strong ESG performance can enhance financial stability and positively affect market perception; however, the specific impacts and timing vary due to differences in company strategies, industry-specific demands, and types of ESG investment. In healthcare, regulatory and operational factors may lead to both immediate and delayed financial effects from ESG practices, particularly in areas like risk management, where Amgen Inc.'s emphasis on board diversity may have diverted resources from developing proactive risk strategies. This analysis demonstrates the value of ESG as a long-term resilience and trust-building strategy, though financial returns may be indirect or gradual. Future research could further clarify these dynamics by examining ESG's influence on additional financial metrics and comparing industry-specific ESG impacts across sectors.

