This workflow is designed to automatically extract Environmental, Social, and Governance (ESG) metrics from PDF reports, structure and clean the data, and perform similarity matching on the extracted metrics to standardize the data. The process includes the following steps:

1. **PDF to Text**: Extract and clean text from PDF reports.
2. **JSON Transformation and Grouping**: Structure and group text data according to specific tags.
3. **Metric Extraction**: Extract specific ESG metrics from the text, generating structured data.
4. **Similarity Matching**: Calculate similarity between extracted metrics and a predefined list of ESG metrics for normalization.

## 1. PDF to Text (`pdf_to_txt.ipynb`)

PDF files contain the complete content of ESG reports, but text extracted directly from PDFs often includes extraneous symbols, line breaks, and other irrelevant information, which makes it unsuitable for further natural language processing (NLP) tasks. Therefore, the first step is to read and clean the content of the PDF to obtain clear, well-separated text.

### Steps
1. **PDF Reading**: Use the `pdfplumber` library to read text content from each page of the PDF, ensuring that the entire content is extracted.
2. **Text Cleaning**: Remove unnecessary whitespace, line breaks, page numbers, and other irrelevant characters, keeping only the relevant text data. Regular expressions and common cleaning rules are applied to remove unwanted information.
3. **Sentence Splitting**: Use regular expressions to split the cleaned text into sentences, ensuring logical separation between sentences. This makes it easier for the Named Entity Recognition (NER) model in the next step to understand the context in each sentence and improve recognition accuracy.

### Output
The result is a clean, segmented text file with extraneous information removed. This text will be passed on to the next step to extract specific ESG metrics.

## 2. JSON Transformation and Grouping (`transform_json.ipynb`)

The extracted text needs to be structured and grouped according to specific fields to create a structured entry for each ESG metric. Each entry includes the "metric" (indicator), "value," and "unit." Therefore, this step transforms text data into a JSON format that is more suitable for analysis.

### Steps
1. **Define Grouping Tags**: Set up `metric`, `value`, and `unit` tags for each data entry, allowing the original data to be grouped based on these tags.
2. **Grouping by Tags**: Traverse the text data and group the content based on the tags, organizing the associated indicators and values into their respective fields.
3. **Generate JSON Data**: Structure the grouped data into JSON format to serve as input for subsequent processing.

### Output
The output JSON file contains individual records for each ESG metric, including details such as the metric name, value, and unit. This JSON data will be used in the following similarity matching step.


## 3. Metric Extraction (`ESG_metric_LLM2.ipynb`)

Using a fine-tuned Named Entity Recognition (NER) model, specific ESG-related terms like "metric name," "value," and "unit" are automatically identified within the text to generate structured ESG data. This model is pre-trained to recognize specific ESG tags.

### Steps
1. **Load Fine-tuned Model**: Load the `Deberta` model fine-tuned on ESG data for named entity recognition.
2. **Text Chunking**: Split long text into smaller chunks for processing, preventing overly long inputs.
3. **Metric Extraction**: Process each text chunk using the NER model to extract the metric name, value, and unit. The tags output by the model are aggregated to ensure continuity.
4. **Structured Data Creation**: Aggregate model outputs into structured data and classify according to metrics, values, and units.

### Output
The result of this step is a structured list of ESG metrics, with each entry containing information like "metric name," "value," and "unit." This data will serve as input for similarity matching.


## 4. Similarity Matching (`simiarity.ipynb`)

To ensure consistency between extracted ESG metrics and predefined standardized ESG metrics, similarity calculation methods are used to compare the extracted metrics with a list of standardized metrics. Each extracted metric is matched to the closest standardized metric based on similarity scores for uniform analysis and reporting.

### Steps
1. **Load Predefined Standard Metrics**: Load a dictionary of standardized ESG metrics.
2. **Vector Representation**:
   - Use TF-IDF vectorization to convert each extracted and standard metric into vectors.
   - Use the BERT embedding model to encode each metric to obtain high-accuracy semantic similarity vectors.
3. **Similarity Calculation**: Compute cosine similarity between each extracted metric and the standard metrics, and select matches with similarity above a defined threshold.
4. **Generate Matching Results**: Pair each extracted metric with the most similar standard metric, forming the final structured data.

### Output
The output of this step is a list of standardized ESG metrics where each extracted metric is mapped to a corresponding standard metric, along with similarity scores. This ensures that the extracted ESG metrics conform to a unified format for ease of analysis and comparison.

## 5. Summary
Through these steps, the workflow achieves a complete process from PDF report extraction to standardized ESG metric output. The final structured data enables automated ESG report analysis and comparison, simplifying ESG data collection and standardization for organizations.