This workflow is designed to automatically extract Environmental, Social, and Governance (ESG) metrics from PDF reports, structure and clean the data, and perform similarity matching on the extracted metrics to standardise the data. The process includes the following steps:

| Python file names   | Basic Description   | 
| ------- | ------- | 
| pdf_to_txt.py   | Extract texts from PDF reports and clean.  |
| divide_quantity_qualitative.py  |  Separate qualitative and quantitative metrics. | 
| llm_model.py  |  Construct a LLM model to extract targeted ESG information from unstructured reports.  |
| supplement_model.py   |  Qualitative metric extraction function and sentiment analysis.  |
| merge_similarity.py   |  Use BERT embeddings to match metrics, filter the data on similarity thresholds. | 
| save_to_db.py   |  Save the processed output files into database.   | 


## 1. `pdf_to_txt.py`
We convert the ESG reports to texts and provide a pipeline to convert PDF files into clean, structured text files, particularly useful for processing documents for further text analysis. 

`pdf_to_clean_text`: Combines `pdf_to_text`, `clean_text`, and `split_into_sentences to create a full pipeline: Extracts text from the PDF. Cleans and splits the text into sentences. Saves the cleaned, sentence-split text to a specified .txt output file.

### Output
The result is a clean, segmented text file with extraneous information removed. This text will be passed on to the next step to extract specific ESG metrics.

## 2. `divide_quantity_qualitative.py`
From the dictionary created, we divide metrics into qualitative and quantitative categories and save them to `.json` files.

**Output**

A `qualitative_metrics_keywords` JSON file and a `quantitative_metrics_keywords` JSON file.

## 3. `llm_model.py`
We define a pipeline for extracting ESG-related metrics from semi-structured text using OpenAI's language model, specifically configured for environmental, social, and governance data. It provides utilities to retrieve ESG indicators, values, units, and confidence scores from raw text and then saves the results in CSV format. 

Here’s an overview of each function.

Class `OpenLLMAPI`: A custom class that interfaces with the OpenAI API for language model completion. It formats prompts and handles model response retrieval.

`create_open_llm` : Initialises an `OpenLLMAPI` instance with the specified model name.

`extract_json`: Parses JSON structures from model responses. This function uses regular expressions to find JSON-like text and then attempts to parse it into Python dictionaries.

`format_confidence`: Ensures confidence scores are formatted as decimals from 0 to 1 with the actual precision level produced by the model, indicating how certain the model is about the accuracy of this extraction from the semi-structured data.

`process_esg_data`: Sets up the prompt for ESG data extraction, reading text lines from a file. For each line, it sends a prompt to the OpenAI model and extracts JSON-based ESG metrics (indicator, value, unit, and confidence score). 

`load_llm_model`: Calls `process_esg_data` to extract and save ESG metrics from the specified text file.

### Output

The results include metrics, values, units, and their respective confidence scores, compiled into a CSV file to ensure the extracted data is readily accessible for further analysis.

## 4. `supplement_model.py`
We extract qualitative ESG metrics and perform sentiment analysis to save structured results into a CSV file. 

Here’s an overview:

In the load_supplement_model function, we initialize a sentiment analysis pipeline using the distilbert-base-uncased-finetuned-sst-2-english model to evaluate sentiment. For each metric in qualitative_metrics_keywords, the function searches for sentences that contain keywords associated with that metric. When a match is found, the sentence is split into sub-sentences (each up to 512 characters), and each sub-sentence is analyzed for its sentiment label and confidence score. Finally, we extract the metric and confidence score from the results, and set the value to 1 to indicate the presence of the metric.

### Output

A `Qualitative_metrics` CSV file contains fields for the metric, the value, and the confidence score.

## 5. `merge_similarity.py`
To ensure consistency between extracted ESG metrics and predefined standardised ESG metrics, similarity calculation methods are used to compare the extracted metrics with a list of standardized metrics. Each extracted metric is matched to the closest standardized metric based on similarity scores for uniform analysis and reporting.

### Steps
1. **Load Predefined Standard Metrics**: Load a dictionary of standardized ESG metrics, ensuring these metrics are recognized standards within the organization or industry.
2. **Vector Representation**:
   - Use TF-IDF vectorization to convert each extracted and standard metric into vectors, allowing for similarity computation.
   - Use the BERT embedding model to encode each metric to obtain high-accuracy semantic similarity vectors. This method leverages deep learning’s semantic representations to identify metrics with similar meanings but different wording.
3. **Similarity Calculation**: Compute the cosine similarity between each extracted metric and the standard metrics, filtering out pairs with similarity above a specified threshold to ensure matching accuracy.
4. **Generate Matching Results**: Assign the highest similarity standard metric to each extracted metric, creating the final structured data. This output data includes each metric paired with a corresponding standardized tag and similarity score.

### Output
The output of this step is a list of standardized ESG metrics where each extracted metric is mapped to a corresponding standard metric, along with similarity scores. This ensures that the extracted ESG metrics conform to a unified format for ease of analysis and comparison.

## 6. `save_to_db.py`

### Output

## 8. Summary
Through these steps, the workflow achieves a complete process from PDF report extraction to standardized ESG metric output. The final structured data enables automated ESG report analysis and comparison, simplifying ESG data collection and standardization for organizations.