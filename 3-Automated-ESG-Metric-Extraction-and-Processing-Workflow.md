This workflow is designed to automatically extract Environmental, Social, and Governance (ESG) metrics from PDF reports, structure and clean the data, and perform similarity matching on the extracted metrics to standardise the data. The process includes the following steps:

1. **PDF to Text**: Extract and clean text from PDF reports.
2. **ESG Data Extraction from Text files**: 
3. **Similarity Matching**: Calculate the similarity between extracted metrics and a predefined list of ESG metrics for normalisation.
4. **Transfer Learning**: 

| Python file names   | Basic Description   | 
| ------- | ------- | 
| pdf_to_txt.py   | Extract text from PDF reports and clean.  |
| divide_quantity_qualitative.py  |  Separate qualitative and quantitative metrics. | 
| llm_model.py  |  Construct a LLM model to extract targeted ESG information from unstructured reports.  |
| supplement_model.py   |  Perform sentimental analysis on each relevant sentences.    |
| merge_similarity.py   |  Use BERT embeddings to match metrics, filter the data on similarity thresholds. | 
| save_to_database.py   |  Save the processed output files into database.   | 

## 1. PDF to Text (`pdf_to_txt.py`)

PDF files contain the complete content of ESG reports, but text extracted directly from PDFs often includes extraneous symbols, line breaks, and other irrelevant information, which makes it unsuitable for further natural language processing (NLP) tasks. Therefore, the first step is to read and clean the content of the PDF to obtain clear, well-separated text.

### Steps
1. **PDF Reading**: Use the `pdfplumber` library to read text content from each page of the PDF, ensuring that the entire content is extracted.
2. **Text Cleaning**: Remove unnecessary whitespace, line breaks, page numbers, and other irrelevant characters, keeping only the relevant text data. Regular expressions and common cleaning rules are applied to remove unwanted information.
3. **Sentence Splitting**: Use regular expressions to split the cleaned text into sentences, ensuring logical separation between sentences. This makes it easier for the Named Entity Recognition (NER) model in the next step to understand the context in each sentence and improve recognition accuracy.

### Output
The result is a clean, segmented text file with extraneous information removed. This text will be passed on to the next step to extract specific ESG metrics.

## 2. `divide_quantity_qualitative.py`
From the dictionary created, we divide metrics into qualitative and quantitative categories and save them to `.json` files.

## 3. `llm_model.py`
We define a pipeline for extracting ESG-related metrics from semi-structured text using OpenAI's language model, specifically configured for environmental, social, and governance data. It provides utilities to retrieve ESG indicators, values, units, and confidence scores from raw text and then saves the results in CSV format. 

Here’s an overview of each function.

Class `OpenLLMAPI`: A custom class that interfaces with the OpenAI API for language model completion. It formats prompts and handles model response retrieval.

`create_open_llm` Function: Initialises an `OpenLLMAPI` instance with the specified model name.

`extract_json` Function: Parses JSON structures from model responses. This function uses regular expressions to find JSON-like text and then attempts to parse it into Python dictionaries.

`format_confidence` Function: Ensures confidence scores are formatted as decimals from 0 to 1 with the actual precision level produced by the model, indicating how certain the model is about the accuracy of this extraction from the semi-structured data.

`process_esg_data` Function: Sets up the prompt for ESG data extraction, reading text lines from a file. For each line, it sends a prompt to the OpenAI model and extracts JSON-based ESG metrics (indicator, value, unit, and confidence score). Results are saved as a CSV file, making the extracted data easily accessible for further analysis.

`load_llm_model` Function: Calls `process_esg_data` to extract and save ESG metrics from the specified text file.

## 3. Metric Extraction (`ESG_metric_LLM2.ipynb`)

Using a fine-tuned Named Entity Recognition (NER) model, specific ESG-related terms like "metric name," "value," and "unit" are automatically identified within the text to generate structured ESG data. This model is pre-trained to recognize specific ESG tags.

• ### Steps
1. **Load Fine-tuned Model**: Load the fine-tuned `Deberta` model, leveraging its NER capabilities to identify ESG metrics. The model uses a `pipeline` method that can be directly applied to extract text.
2. **Text Chunking**: To avoid errors from excessively long text inputs, split the cleaned text into smaller chunks, with each chunk within the model’s maximum input length.
3. **Metric Extraction**: Use the NER model to process each text chunk, extracting the metric name, value, and unit from each section. The model labels each word, aggregating tags to ensure complete, continuous data extraction.
4. **Structured Data Creation**: Aggregate the model’s output into structured data entries, classifying them as “metric name,” “value,” and “unit” to form a structured list of entries.

### Output
The result of this step is a structured list of ESG metrics, with each entry containing information like "metric name," "value," and "unit." This data will serve as input for similarity matching.


## 4. Similarity Matching (`simiarity.ipynb`)

To ensure consistency between extracted ESG metrics and predefined standardized ESG metrics, similarity calculation methods are used to compare the extracted metrics with a list of standardized metrics. Each extracted metric is matched to the closest standardized metric based on similarity scores for uniform analysis and reporting.

### Steps
1. **Load Predefined Standard Metrics**: Load a dictionary of standardized ESG metrics, ensuring these metrics are recognized standards within the organization or industry.
2. **Vector Representation**:
   - Use TF-IDF vectorization to convert each extracted and standard metric into vectors, allowing for similarity computation.
   - Use the BERT embedding model to encode each metric to obtain high-accuracy semantic similarity vectors. This method leverages deep learning’s semantic representations to identify metrics with similar meanings but different wording.
3. **Similarity Calculation**: Compute the cosine similarity between each extracted metric and the standard metrics, filtering out pairs with similarity above a specified threshold to ensure matching accuracy.
4. **Generate Matching Results**: Assign the highest similarity standard metric to each extracted metric, creating the final structured data. This output data includes each metric paired with a corresponding standardized tag and similarity score.

### Output
The output of this step is a list of standardized ESG metrics where each extracted metric is mapped to a corresponding standard metric, along with similarity scores. This ensures that the extracted ESG metrics conform to a unified format for ease of analysis and comparison.

## 5. Adding Confidence Scores to Extracted Metrics

To assess the accuracy and reliability of the extracted ESG metrics, we generate a confidence score for each extraction result, represented as a decimal between 0 and 1. This confidence score is derived from the model’s internal feedback mechanism, reflecting the model’s self-assessed certainty in its output. A high confidence value indicates that the model is more certain about the extraction result, while a low confidence value suggests that the result may be less accurate. This scoring approach provides a useful reference for further data analysis.

### Steps
1. **Handling Percentage Formats**: The `format_confidence` function checks if the confidence score is provided in a percentage format (e.g., `"98.5%"`). When a percentage is detected, the function strips the `%` symbol, converts the score to a decimal, and formats it with six decimal places. For instance, a confidence of `"98.5%"` is transformed to `0.985000`, making it compatible with other decimal-formatted scores.
2. **Standardizing Numeric Formats**: If the confidence score is already a decimal number, `format_confidence` formats it directly to six decimal places. This helps maintain consistency, ensuring that all scores, whether initially presented as percentages or decimals, follow the same precision level.
3. **Error Handling**: The function includes error handling to manage cases where the confidence score cannot be converted to a decimal. If an invalid format is encountered, the function returns `None`, allowing the program to handle such cases gracefully.

### Output
By formatting all confidence scores to a uniform decimal representation, this approach enhances data reliability and consistency, facilitating accurate comparisons and further analysis. These standardized confidence scores act as a quantitative indicator of metric reliability, supporting higher-quality data processing and validation.

## 6. Qualitative Sentiment Analysis (`ESG_Qualitative.ipynb`)
We conduct sentiment analysis on qualitative ESG data to identify sentiment orientation within text, indicating whether each segment expresses a positive, negative, or neutral tone. Analyzing the sentiment within qualitative ESG data provides insights into stakeholder perspectives and potential concerns that might not be evident from quantitative metrics alone.

### Steps

1. **Text Preprocessing**: ESG-related texts are first cleaned and preprocessed to remove unnecessary symbols, stopwords, and other elements that may interfere with the sentiment analysis.
2. **Sentiment Model Selection**: A pretrained sentiment analysis model is loaded, which, while trained on general sentiment data, is adaptable to ESG contexts. The model uses NLP techniques to classify each text segment based on sentiment.
3. **Sentiment Classification**: Each text segment is processed through the model to determine its sentiment category (positive, negative, or neutral).
Result Storage: Sentiment classification results are saved, including details such as sentiment type and classification confidence score.

### Output
The output is a structured dataset that associates each ESG text segment with its sentiment classification. This qualitative dataset will later be merged with structured ESG metrics for a more comprehensive view of ESG factors.

## 7. Merging Sentiment Analysis with Structured Data (`ESG_metric_similarity_merge.ipynb`)
Once we obtain sentiment data, we focus on merging the sentiment classifications with quantitative or structured ESG metrics. Using BERT embeddings, we integrate qualitative sentiment data with structured ESG metrics based on semantic similarity, creating a cohesive dataset that aligns both qualitative and quantitative insights.

### Steps

1. **Embedding Sentiment Data**: Generate BERT embeddings for each sentiment-labeled text segment to create numerical representations that can be used for similarity calculations.
2. **Embedding Structured ESG Metrics**: Similarly, structured ESG metrics are transformed into embeddings using BERT, ensuring a consistent format for comparison with sentiment data.
3. **Similarity Calculation**: Using cosine similarity, each sentiment embedding is compared to the structured ESG metric embeddings. High similarity scores indicate strong alignment between the sentiment data and the structured metric, supporting the merging process.
4. **Merging Data**: Based on similarity scores, sentiment data and corresponding ESG metrics are combined into unified records, aligning both sentiment context and quantitative metrics within a single entry.
5. **Saving Merged Dataset**: The final merged dataset includes both qualitative sentiment classifications and structured ESG metrics, ready for comprehensive analysis.

### Output 
The merged output is a unified ESG dataset in which each entry reflects both sentiment (qualitative) and structured metrics (quantitative), linked through BERT-based semantic similarity. This integrated dataset enables richer, multifaceted ESG analysis, providing insights into both measured performance and sentiment context within ESG data.




## 8. Summary
Through these steps, the workflow achieves a complete process from PDF report extraction to standardized ESG metric output. The final structured data enables automated ESG report analysis and comparison, simplifying ESG data collection and standardization for organizations.