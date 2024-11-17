# 7.1 Purpose of Data Visualization 
The ___ESG___ data dashboard is designed to help users gain a comprehensive understanding of a company's performance across ___environmental___, ___social___, and ___governance___ dimensions. Through a series of well-designed table and charts, users can quickly grasp a company's overall performance in sustainability, its relative competitiveness in ___ESG___, as well as the details of specific indicators. The design is intended to help users identify the strengths and weaknesses of a company and to support company executives, investors and regulators in making more informed decisions about sustainability.

___Design Objectives:___

___Comprehensive assessment___: Through the display of  total score calculated by our team's score model, users can quickly grasp the company's overall ___ESG___ performance.

___In-depth analysis___: Compare a company's score with industry averages across environmental, social and governance dimensions to help users clearly identify a company's performance in each segment.

___Flexible selection___: Provides the function of selecting the display of 21 specific ___ESG___ indicators, enabling users to customize the display content according to the areas of concern to meet different needs.

___Report Summary and Recommendations___: Generate summaries and recommendations for improvement based on ___ESG___ performance, providing valuable references for different roles of stakeholders to optimize corporate sustainability strategies.

# 7.2 Chart Interpretation
## 7.2.1 ESG Total Score Dashboard
The dashboard presents a company's total ___ESG score___, providing users with a quick overview of the company's overall performance in sustainability. The total score is calculated by our team's scoring model, making it easier for management, investors or regulators to quickly identify a company's overall performance in terms of sustainability. 

___Insights___: A high ___total ESG score___ suggests that the company performs well on ___ESG___ and aligns with the industry's sustainability standards, while a lower score may indicate there are areas that need improvement.
<div align="center">
    <img src="https://github.com/ariahuang314/groupproject/blob/GroupB_ESG_estimate/Visualization/images/ESG_totalscore.png" alt=" ESG Dashboard" width="500"/>
</div>
<div align="center">
    Figure1 ESG Dashboard
</div>

## 7.2.2 Histograms of E, S, G Scores
To present E, S, and G scores, we try a variety of methods, including horizontal bar charts and circular charts, and ultimately choose a bar chart paired with an industry mean line. This design visually compares a company's ESG scores with the industry average, as shown in Figure 2, and allows users to quickly understand a company's relative competitiveness in the industry.

___Insights___: These charts help management and investors quickly grasp a company's competitiveness in each dimension, relative to other campany's in the same industry. For instance, a score below the industry average on a specific dimension could indicate that the company has areas of weakness that require attention.
<div align="center">
    <img src="https://github.com/ariahuang314/groupproject/blob/GroupB_ESG_estimate/Visualization/images/Three_Scores.png" alt=" Three Scores" width="500"/>
</div>
<div align="center">
    Figure2 E Score, S Score and G Score with Industry Mean Line
</div>

## 7.2.3 Histogram of ESG Metrics
To further analyze a company's specific performance across the 21 ___ESG___ metrics, we use bar charts to show how a company performs in areas such as carbon intensity, board independence and so on. After trying radar and rose charts, we choose bar chart to show 21 metrics, which is shown in Figure 3. By displaying the scores of each specific metric in a bar chart, users can quickly see how a company performs on each segment and compare it with the industry average.

___Insights___: The  bar chart provides users with insights into a company's performance on specific ___ESG metrics___. For example, looking at the scores of 21 metrics can help leaders figure out which parts of the business need more effort or investment.
<div align="center">
    <img src="https://github.com/ariahuang314/groupproject/blob/GroupB-ESG-estimate/Visualization/images/Metrcis%20Bar%20Chart.png" alt=" Histogram of ESG Metrics" width="500"/>
</div>
<div align="center">
    Figure3 Histogram of ESG Metrics
</div>

## 7.2.4 Interactive Table and Bar Chart
To meet the individual needs of different users, this section provides a flexible indicator selection function. After users choose specific environmental, social, or governance indicators, the system will automatically generate a detailed table and bar chart, facilitating users to analyze the scores of individual or multiple indicators.

___Insights___: By freely selecting indicators to display, users are able to focus on the metrics of ___ESG___ that they care about. This flexibility allows the dash board to meet different decision-making needs. For instance, investors may focus on investment risks, while management may be more interested in specific metrics in environmental or social areas.
<div align="center">
    <img src="https://github.com/ariahuang314/groupproject/blob/GroupB-ESG-estimate/Visualization/images/Interactive_Chart.png" alt=" Interactive Bar Chart" width="500"/>
</div>
<div align="center">
    Figure4 Interactive Bar Chart
</div>

## 7.2.5 Summary and Recommendations of Company report 
A summary report is generated based on the company's performance data across environmental, social and governance areas, providing users with intuitive insights and practical recommendations. The report is aimed at management, investors and regulators, helping them to optimize their sustainability strategy across all dimensions and identify key areas for improvement.

___Insights___: The summary and recommendation report not only helps users understand the reasons behind their company's ___ESG score___, but also provides them with references for further optimization in order to enhance sustainability in future development.
<div align="center">
    <img src="https://github.com/ariahuang314/groupproject/blob/GroupB-ESG-estimate/Visualization/images/Suggesions.png" alt=" Suggestion" width="500"/>
</div>
<div align="center">
    Figure5 Summary and Suggestions
</div>

# 7.3 Code Implementation Overview
To achieve the aforementioned functionality, the code is organized into several key components:

___Data Acquisition___: ESG data is extracted by the NLP model, and the scores are calculated by the scoring model created by our teammates.
[More details about the Score Model](https://github.com/ariahuang314/groupproject/wiki/5-Scoring-Model)

___Visualization Generation___: We use dash and Plotly to create charts. Each chart is dynamically adjusted according to the ___ESG___ report uploaded by the user.

___Interaction Design___: This feature allows users to interact by selecting ___ESG___ indicators, which in turn generates corresponding bar chart and table based on users' choices.

___Layout and Styling___: The layout is designed to ensure that all charts are aesthetically pleasing and easy to read, with a consistent display effect across different devices.

___Summary and Recommendation Generation___: Based on the ESG data, specific summaries and recommendations are generated to help users identify and improve key areas.

This structured approach ensures that the dashboard not only presents current scores but also highlights a company's strengths and areas for enhancement, providing valuable insights for management, investors, and regulators.

# 7.4 Summary
The ___ESG___ data dashboard serves as a tool for users to visualize a company's performance across ___environmental___, ___social___, and ___governance___ aspects through an array of charts and graphs. The dashboard, which includes an aggregate view, sub-dimension scores, detailed indicator analysis, a flexible selection feature, and a summary recommendation module, forms a comprehensive tool for presenting ___ESG___ performance. It not only provides insights into current ___ESG___ scores but also highlights the company's strengths and areas for improvement across various dimensions, assisting users in making informed decisions.
